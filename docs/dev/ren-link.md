# Ren Link: the connection between RenIsland and a phone

One phone, one PC, the same Wi-Fi, no server in between. The PC part is `src-tauri/src/link/`, the phone part is `android/`. Both check themselves against `docs/dev/ren-link-vectors.json`.

## Pairing

The PC shows a QR code for five minutes:

`renlink://pair?v=1&h=<ip>&p=<port>&i=<id, 32 hex>&k=<key, 64 hex>&n=<PC name, percent-encoded>`

`k` holds 32 random bytes and works once. Whoever sees the code can pair, so it is only shown while the user asks for it. Pairing gives a lasting key that replaces `k`; the id stays. The PC keeps `id` and key in the Windows Credential Manager, the phone keeps them encrypted with a key of the Android Keystore.

## Connection

The PC listens on TCP at its LAN address, at the first free port of 47920 to 47929, only while a phone is paired or the code shows. The phone connects.

All numbers are big-endian. `K` is the pairing key in mode 0 and the lasting key in mode 1. Public keys are uncompressed P-256 points (65 bytes), new for each connection. `||` joins bytes; quoted texts are ASCII without a terminator.

| Step | Bytes |
|---|---|
| hello, phone to PC (118) | `"RLK1" || mode (1) || id (16) || phone public key (65) || HMAC-SHA256(K, "renlink1 hello" || everything before)` |
| welcome, PC to phone (97) | `PC public key (65) || HMAC-SHA256(K, "renlink1 welcome" || hello || PC public key)` |

Both then compute `Z` (the ECDH x coordinate, 32 bytes) and

`HKDF-SHA256(salt = K, input = Z, info = "renlink1 keys" || SHA-256(hello || welcome), 96 bytes)` = `up (32) || down (32) || lasting (32)`

`up` encrypts what the phone sends, `down` what the PC sends. `lasting` counts in mode 0 only. A wrong id, code or point closes the connection without an answer.

Each frame is `length (4) || AES-256-GCM ciphertext with its 16 byte tag`. The nonce is four zero bytes and an 8 byte counter that starts at 0 for each direction. A frame holds at most 70000 bytes of plaintext. The first plaintext byte tells the kind: `0` a UTF-8 JSON object, `1` a piece of a file: `file id (4) || up to 65536 bytes`.

The phone sends `hi` first, the PC answers with `hi`. Only then does either side treat the other as connected, and only then are the pairing key dropped and the lasting key kept. A side that sent nothing for 30 s sends `ping`; one that heard nothing for 75 s closes. The phone also answers every `ping`, since its own timer rests while it sleeps; the PC does not. A newer connection replaces the older one.

`bye` only reaches a side that is connected. A phone whose PC unpaired it while it was away is refused, says so and asks for a new code. A PC whose phone unpaired while away goes on waiting for it until it is unpaired there too.

## Finding the PC again

The phone tries the last address first. If that fails it sends a UDP broadcast to the ports 47920 to 47929:

`"RLQ1" || id (16) || nonce (16) || HMAC-SHA256(K, "renlink1 probe" || id || nonce)`

The PC listens on UDP at the same port number as TCP and answers only a right code, with

`"RLA1" || TCP port (2) || HMAC-SHA256(K, "renlink1 here" || nonce || port (2))`

## Messages

Every JSON object has `t`. A receiver ignores a `t` it does not know and leaves out fields it cannot read. Texts are cut by the sender at the limits below, and by the receiver again; the limits count characters, which the phone counts in UTF-16 units and the PC in code points. A message whose JSON does not fit a frame is not sent: a text of 65536 bytes full of quotes is one.

| `t` | From | Fields |
|---|---|---|
| `hi` | both | `name` (60), `app` version, and from the phone `battery` as below or null |
| `ping` | both | |
| `bye` | both | the other side unpaired or paired with another: forget the key of this id |
| `battery` | phone | `level` 0 to 100, `charging` |
| `media` | phone | `title` (200), `artist` (200), `app` (60), `playing`, `pos` ms, `dur` ms (0: unknown), `art` id or null, `skips` (false: no next song, as on the radio; true when left out); `title` null when nothing plays |
| `art` | phone | `id` text, `jpg` base64 of a JPEG of at most 40 KB, sent once before the first `media` that names it |
| `notif` | phone | `key` (never cut, as it only goes back; over 1200 bytes the PC leaves the message out), `pkg` (200), `app` (60), `title` (200), `text` (2000), `when` ms, `reply` whether it can be answered, `open` whether the phone opens it when asked (false when left out, as by an older phone); the same `key` again replaces it |
| `icon` | phone | `pkg`, `png` base64 of at most 20 KB, once per connection before the first `notif` of that app |
| `gone` | phone | `key` |
| `replied` | phone | `key`, `ok`: whether a `reply` went to its app, `held`: the app has not taken it after 3 s, as one that Android has frozen. Sent again without `held` once it has. A phone that is too old for `held` leaves it out |
| `cmd` | PC | `do`: `play`, `pause`, `next`, `prev` |
| `reply` | PC | `key`, `text` (2000) |
| `dismiss` | PC | `key` |
| `open` | PC | `key`: open on the phone what this notification is about, only sent where its `open` is true |
| `opened` | phone | `key`, `ok`: whether it did. Not while the phone is locked or its screen is off |
| `text` | both | `text` (65536 bytes of UTF-8 at most), goes to the other clipboard |
| `ring` | PC | `on`: ring loudly, or stop |
| `ringing` | phone | `on`: whether it does. A phone that is too old for `ring` sends nothing, which the PC tells its user after 4 s |
| `wants` | phone | `sync`, `control`: what the phone's user has switched on. Sent once either is on and after every change |
| `allows` | PC | `sync`, `control`: what the PC's user allows, sent as the answer to `wants` and after every change |
| `have` | both | `kind` (`task` or `note`), `all`: an object of `id` to `changed` with at most 1000 entries, `ask`: whether the other side should answer with its own |
| `item` | both | `kind`, `item` as below |
| `do` | phone | `do`: `look`, `play` (or pause), `next`, `prev`, `volume` with `to` 0 to 100, `mute` with `to` 0 or 1, `lock` |
| `pc` | PC | `title` (null when nothing plays), `artist`, `playing`, `volume` 0 to 100, `muted`. The answer to every `do`, and for two minutes after the last one also sent when the song changes |
| `file` | both | `id` 32 bit, odd from the PC and even from the phone, `name`, `size` up to 2 GiB; its pieces follow in order, mixed with other frames |
| `fileEnd` | sender | `id`, all pieces sent |
| `fileOk`, `fileErr` | receiver | `id`; `fileErr` also comes from a sender that gives up |

## To-dos and notes on both

Nothing of `have` and `item` counts before both users want it: the phone's switch **To-dos and notes** and the PC's **Sync to-dos and notes**. The PC forgets its yes when another phone is paired, and its backup does not hold it. The same holds for `do` with **Control the PC**; there is no command to unlock, start a program or type.

An item is `id` (100), `text` (500 for a to-do, 20000 for a note), `changed` ms and, where it has them, `done`, `due` and `at` of a to-do, `base` of a note, and `gone` ms when it is in the trash. An item that breaks a limit is refused as a whole. The PC takes no new item from the phone once it keeps 3000 of a kind, deleted ones included, or a million characters of notes.

After `allows` with `sync`, the phone sends its `have` with `ask` for both kinds. The PC answers with its own `have` without `ask` and with the items that the phone lacks or has in an older state; the phone then does the same. Later every change goes across as an `item` at once.

- The later `changed` wins. A side that alters an item always gives it a later time than it had, even when the other clock is ahead.
- A change is known by when it was made, also when the other device was away then.
- `base` is the `changed` that both last had in common. A note altered on both sides since then stays as two: the side whose words are older keeps them under a new id.
- A deleted item stays as an id with `gone` for 180 days, so that it is not brought back, and its words for 30 days.
- The PC's one note of the Notes tool has the id `pc`. Deleting it on the phone leaves the text on the PC; emptying it on the PC puts it in the phone's trash. A to-do or note that is longer on the PC than the phone keeps stays there as it is, and the phone's version of it does not replace it.
- A to-do from the phone goes to the PC's first project. Its star, colour and project stay the PC's own matter, a note's pin the phone's.

## Files

The receiver never uses the file's name as a path: it cleans it, puts the file in its own folder and never over another one. A file whose bytes do not add up to `size` is deleted.
