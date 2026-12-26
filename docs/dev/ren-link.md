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
| `notif` | phone | `key` (never cut, as it only goes back; over 1200 bytes the PC leaves the message out), `pkg` (200), `app` (60), `title` (200), `text` (2000), `when` ms, `reply` whether it can be answered; the same `key` again replaces it |
| `icon` | phone | `pkg`, `png` base64 of at most 20 KB, once per connection before the first `notif` of that app |
| `gone` | phone | `key` |
| `replied` | phone | `key`, `ok`: whether a `reply` went to its app |
| `cmd` | PC | `do`: `play`, `pause`, `next`, `prev` |
| `reply` | PC | `key`, `text` (2000) |
| `dismiss` | PC | `key` |
| `text` | both | `text` (65536 bytes of UTF-8 at most), goes to the other clipboard |
| `file` | both | `id` 32 bit, odd from the PC and even from the phone, `name`, `size` up to 2 GiB; its pieces follow in order, mixed with other frames |
| `fileEnd` | sender | `id`, all pieces sent |
| `fileOk`, `fileErr` | receiver | `id`; `fileErr` also comes from a sender that gives up |

The receiver never uses the file's name as a path: it cleans it, puts the file in its own folder and never over another one. A file whose bytes do not add up to `size` is deleted.
