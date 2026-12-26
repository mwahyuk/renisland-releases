# Contributing to RenIsland

Bug reports and ideas are welcome as [issues](https://github.com/mwahyuk/renisland-releases/issues), and so are patches against the source archive of a release. Before you send one, run `npm run typecheck`, `npm test`, `npm run i18n` and `cargo test`. Interface text goes through `t()` with the German text as its id; the English text goes in `src/i18n/en.json` and the other languages in their own file in that folder. Contributions are released under the GPL-3.0, like the rest of the project.

## Names from Crest

RenIsland is a fork of [Crest](https://github.com/andrealo20/crest). Names users never see still say `crest` on purpose, so changes can be compared and merged: the Rust library, the window classes, the `crest://` scheme, `crest-notify`, the credential prefix and the backup format. Interface texts say "Crest" in the dictionaries too, and `t()` shows them as "RenIsland".

## Build from source

Built with **Tauri 2, React 19, TypeScript, Motion and Tailwind 4**. The app uses WebView2 instead of bundling Chromium, which keeps the release build at a few megabytes. Animations stay smooth because the window itself never resizes. Only the content inside it moves.

Motion uses the springs in `src/design/motion.ts` and moves transform and opacity where it can. The panel is never blurred with CSS as it opens or switches tools: a blur over the whole panel cost a 50-70 ms frame on every open in WebView2 at 200%. The glass (`src/notch/glass`) blurs without CSS: it blurs each copy of the screen once, into the mip levels of a WebGL texture (1-2 ms), and each frame only reads them, in about 0.1 ms of GPU; its canvas is sized at the start of a transition, never per frame.

Prerequisites:

- Node.js 24. Node 22 or newer builds the app; `npm test` runs the TypeScript test files directly, which needs Node 22.18 or later.
- Rust (stable).
- WebView2 (part of Windows 11; on Windows 10 the installer fetches it).
- On Windows, the Visual Studio Build Tools with the C++ workload and a Windows 11 SDK, required for linking.
- On Linux, the libraries listed under [Linux](#linux) below instead of WebView2 and the Visual Studio Build Tools.

```bash
npm install
npm run dev        # browser with a fake desktop, ?slow=4 slows animations for tuning
npm run tauri dev  # the real app, run it in PowerShell
npm test           # frontend tests
npm run typecheck  # before every commit
npm run i18n       # finds German text outside t() and ids missing from en.json (add --fix for TODO entries)
cd src-tauri && cargo test   # backend tests
cd android && ./gradlew testDebugUnitTest lintDebug   # the phone app, with a JDK and the Android SDK
```

In the browser, `?showcase` switches to English with curated demo data (music, Discord call, portfolio, chat).

To build a standalone executable:

```bash
npx tauri build --no-bundle   # result: src-tauri/target/release/renisland.exe
```

Run Tauri and Cargo commands from PowerShell. In Git Bash, `/usr/bin/link` shadows the MSVC linker and the build fails.

### Linux

The Linux port is experimental and community-maintained: the setup it has been tried on is GNOME on Wayland, through XWayland. An X11 session and other desktops (KDE, Xfce, tiling window managers) are built to work but have not been tried. CI builds and tests it on Ubuntu. Build libraries (the Ubuntu or Debian names; other distributions ship the same libraries):

```bash
sudo apt install libwebkit2gtk-4.1-dev libasound2-dev libudev-dev libxdo-dev libayatana-appindicator3-dev librsvg2-dev
# Fedora (names not tried): webkit2gtk4.1-devel alsa-lib-devel systemd-devel libxdo-devel libayatana-appindicator-gtk3-devel librsvg2-devel
# Arch (names not tried):   webkit2gtk-4.1 alsa-lib systemd-libs xdotool libayatana-appindicator librsvg
```

TLS is rustls on Linux, so there is no `libssl-dev`. `npm run tauri dev` and `cargo test --lib` run as above. At run time the mixer and the equalizer use PipeWire's `wpctl`, `pw-dump` and `pw-record`, the music uses MPRIS and saved keys use the desktop's Secret Service (GNOME Keyring, KWallet or KeePassXC), each only matters for its own feature.

A Wayland client cannot place its own window or read the pointer, so on a Wayland session RenIsland runs through XWayland (`GDK_BACKEND=x11`, set in `main.rs`). `CREST_WAYLAND=1` keeps native Wayland, where the notch will not stay at the screen edge. The Rust side of the port is `src-tauri/src/linux/`, which mirrors `macos/`; call sites reach either through the `native` alias in `lib.rs`. The app does not look for updates on Linux (`latest.json` has no Linux entry).

Global shortcuts (Settings, Shortcut) are X11 key grabs, and on a Wayland session they did not work from other apps on GNOME 50: the notch opens by hover or from the tray icon instead. The `GlobalShortcuts` portal is the way to make them work there; it is not done yet.

### Releasing

RenIsland is released from a Windows PC with `scripts/release.mjs`. The source lives in a private repository; installers, the update feed, the guides and a source archive of every version go to the public [renisland-releases](https://github.com/mwahyuk/renisland-releases).

1. Write the notes: an entry for the version at the top of `src/changelog.json` (the app's What's new screen and the release page).
2. Set the version with `npm run bump 2.1.0`, run the checks and commit.
3. Run `npm run release -- --dry-run`, which builds, signs and collects everything in `dist-release/` without uploading it.
4. Try the installer from `dist-release/`, then run `npm run release -- --upload`, which uploads those same files as release `v2.1.0` and updates the public repository's README, guides and changelog.

The source archive is made from the files on disk at the moment of the build (all but the ignored ones), so it is always the code the installer was built from, committed or not. Updates are signed with the key in `~/.tauri/renisland-updater.key`, which never goes into a repository. Without it, installed copies cannot be updated any more: keep a backup.

The wallpaper collection's full-size pictures are in the release `wallpapers-1` of the public repository, marked as a prerelease so it never counts as the latest release, which the updater reads. Each file must match its SHA-256 in `src-tauri/src/wallpaper.rs`.

### Project layout

```
src/            React frontend: notch shape, tools, design tokens, i18n
src-tauri/      Rust backend: window, hit testing, tray and the Windows APIs
android/        Ren Link, the phone app of the Phone tool (Kotlin); its protocol is docs/dev/ren-link.md
scripts/        Helper scripts such as the version bump and the i18n check
docs/           Longer guides, such as live notices and crest-notify
```
