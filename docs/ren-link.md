# Ren Link

Ren Link is RenIsland's app for Android. It draws an island around the phone's front camera and connects the phone with RenIsland on your PC. The island works without a PC too.

It is free, has no account and no ads, and is under the same [GPL-3.0](../LICENSE) as RenIsland. It speaks English and Indonesian.

- [What it does](#what-it-does)
- [Install](#install)
- [Pair it with the PC](#pair-it-with-the-pc)
- [Permissions](#permissions)
- [Your data](#your-data)
- [When something does not work](#when-something-does-not-work)
- [Update and uninstall](#update-and-uninstall)

## What it does

### On the phone

| Page | What is on it |
| --- | --- |
| **Home** | The song with its lyrics, or the time and what comes next |
| **Calendar** | The next seven days, with Google Calendar's events once you allow it |
| **To-do** | Tasks with reminders. A time you type along sets one, as in "meeting tomorrow at 9" or "rapat besok jam 9" |
| **Notes** | Your notes, the pinned ones first |
| **Bookmarks** | Links with groups and a search. **Keep in bookmarks** in the share menu adds one |
| **Prayer** | Kemenag's times for cities in Indonesia, each one silent, with a reminder or with an adhan from your own file. The app also shows the direction of the qibla |
| **Radio** | Internet stations, with a clock that stops them |
| **PC** | What goes to the PC, and its song and volume once both sides allow it |

- **The closed island** shows what matters now: a call, a timer, navigation, the minutes left before a prayer, the song or a new notification. A tap opens the page it is about. At rest it shows a pair of eyes, the clock or nothing.
- **Notifications** show all of their text, a chat's last messages, the picture and the app's own buttons, with **Reply** and **Open**. Ren Link keeps them for 30 days if you leave that on, by day and with a search. A one-time code can be copied with one tap.
- **The app** has the same pages at full size. The bar at the lower end holds four places of your choice, and **Menu** has all of them.
- **The home screen** can hold a widget with the next prayer and the first to-dos, and Android's quick settings a tile that switches the island.
- **Settings** change the island's size, position, corners and glass, which pages it has and in which order, and which apps may show notifications.

### With the PC

- The phone's battery, song and notifications show in RenIsland's notch. You can answer a message there, or open it on the phone while that is unlocked.
- Text and files go both ways. On the phone, **Send to PC** is in every app's share menu.
- The PC can make a lost phone ring, also when it is silent.
- **To-dos and notes** can be the same on both, and the phone can change the PC's song and volume and lock it. Both are off until you allow them on the phone and on the PC.

## Install

You need a phone with Android 10 or later.

1. On the phone, open the [latest release](https://github.com/mwahyuk/renisland-releases/releases/latest) and download `RenLink_<version>.apk`.
2. Open the file. Android asks once whether the browser may install apps.
3. Open Ren Link and allow what its first page lists under **Still to allow**. Each line says what it is for.

If Android calls one of them a **restricted setting**, which it does for apps from outside the Play Store, open Ren Link's app info, choose **Allow restricted settings** in the menu at the top right, and try again.

## Pair it with the PC

1. On the PC, switch **Phone** on in RenIsland under **Settings → Choose tools**.
2. Open the Phone tool and click **Pair a phone**. It shows a QR code for five minutes.
3. In Ren Link, open **PC**, tap **Pair a PC** and scan the code.

From then on the two connect by themselves whenever both are on the same Wi-Fi. If Windows Defender Firewall asks, allow RenIsland on private networks. One phone is paired with one PC at a time.

## Permissions

Ren Link asks for each when it is needed, and works without the ones you leave out.

| Permission | What it is for |
| --- | --- |
| Accessibility service | Drawing the island over the status bar, which Android allows in no other way. It gets no events and cannot read the screen or what you type |
| Notification access | Showing notifications and the song on the island and the PC |
| Notifications | Reminders, and saying that something came from the PC |
| Running in the background | Keeping the connection while the screen is off, and reminders on time |
| Camera | Scanning the pairing code |
| Calendar | Showing your events. They are only read |
| Approximate location | The direction of the qibla, only when you ask for it |
| Do Not Disturb | Hiding Android's own pop-ups, only when you switch that on |

## Your data

- What you write and the notifications that are kept stay in the app's own storage on the phone, and are left out of Android's backup.
- Between the phone and the PC everything is encrypted with a key that only those two have, and goes through no server.
- Ren Link goes online for the prayer times (api.myquran.com), the radio (radio-browser.info and the station's own server), lyrics while they are on (lrclib.net), and once a day to look for a new version (github.com).

[PRIVACY.md](../PRIVACY.md) says when each of these happens and what it sends. How the two talk is described in [dev/ren-link.md](dev/ren-link.md).

## When something does not work

**The island is gone.** Some phones' own cleaners switch the accessibility service off. Ren Link then sends a notification that leads to Android's page, where you can switch **Ren Link island** on again. Look for a setting that lets Ren Link run in the background, too.

**The phone does not find the PC.** Check that both are on the same Wi-Fi, that it is not a guest network, and that RenIsland is allowed in Windows Defender Firewall for private networks.

**Every notification shows twice.** Android shows its own pop-up as well. **Settings → Notifications** in Ren Link has two ways to hide it, per app or for all.

**A reply does not go out.** Some phones put apps to sleep, and those take a reply only when they wake up. Ren Link says so and offers to open the app, which lets the reply through.

**A timer of the vivo clock does not show.** OriginOS shows it in an island of its own and hands it to no other app.

**A banking app refuses to open.** Some may object to an accessibility service or to apps from outside the Play Store. Switch **Ren Link island** off in Android's accessibility settings while you use it. If the bank has blocked your account, only the bank can lift that.

Anything else? Open an [issue](https://github.com/mwahyuk/renisland-releases/issues/new/choose) with the phone's model and its Android version.

## Update and uninstall

Ren Link looks for a new version once a day while it is open and says so on its **Home** page. Download the new file and install it over the old one: your data, the permissions and the pairing stay.

Uninstalling deletes everything the app kept. **Settings → Backup → Save a backup** writes your to-dos, notes and bookmarks to one file first. That file has no password.
