# audio-player

A small web-controlled audio player for a Dell Wyse 3040 running Alpine
Linux. The program plays sound out loud through an external USB sound card
when it's plugged in, falling back to the device's own built-in speaker
otherwise. A web page (dark background, orange accents) served on port 3000 is
the remote control: pick a file, play/pause, loop (on by default), start
over, adjust volume, set a sleep timer, and pick which sound card to play
through (see below). It can also record from a capture card (Capture mode,
below). It's a PWA, so it can be
installed to a phone's home screen ("Add to Home Screen" in the browser
menu) and launches full-screen like an app. Playback state (track,
position, volume, loop, play/pause) is saved to disk as it changes, so a
service restart or crash comes back exactly where it left off. A pending
sleep timer is saved the same way, so it still fires even across a restart.

The sleep timer pauses playback at a chosen clock time instead of sounding
an alarm: tap the sleep timer button to open the device's own native time
picker (no on-page text box or popup of our own), pick a time, and the
volume fades out over the last 2 seconds before pausing. The button turns
orange and shows the picked time once it's set; tap the `x` next to it to
remove it. It repeats every day at that time until removed - it's not a
one-off. It's driven by the server, not the browser tab, so it still fires
even if the phone is asleep or the page is closed.

The pill under the title ("Playing through ...") says which device is
actually playing, and tapping it opens a list of every sound card the
device can see right now, by name. Until a card is picked, it uses the
USB-card-with-fallback behavior above (Automatic). Picking one plays through
that card; if it's unplugged, sound moves to the built-in speaker, and goes
back to the picked card when it's plugged in again. The choice is saved to
an `output_device.json` file next to `STATE_FILE`, so it survives a
restart. The list has no "Automatic" entry; to go back to it, delete
`output_device.json` and restart the service.

Swiping the middle of the page left switches to Capture mode, and swiping
right goes back to Play mode. The mode is held by the server, so every
phone shows the same one, and the player always starts in Play mode after a
restart. In Capture mode:

- The track is paused, and the sound from the capture card plays live
  through the current output. The volume slider sets how loud that is; it
  doesn't change the recording.
- The "Recording from ..." pill picks the capture card from every card that
  can record (USB inputs and the built-in one). Until one is picked, or
  while the picked one is missing, the newest card that can record is used.
  The choice is saved to `capture_device.json` next to `STATE_FILE`.
  With no card that can record, the pill says "No capture device found",
  the card's title reads "Recording unavailable", the rest of the card is
  faded, and the record button is disabled.
- The record button saves a WAV file named `capture-YYYY-MM-DD-HH-MM.wav`
  (local time) into the music folder, at 48 kHz, 16-bit, with the card's own
  channel count. The card shows how much has been recorded and how much
  space is free on the music folder's disk (`capture.freeBytes` and
  `capture.totalBytes` in the status). While recording, the file's name is
  the card's title (it's left out of the file list), the button turns red,
  and swiping and the capture picker are locked. The output picker still
  works. Once
  stopped, it's a normal file in the list.
- A recording stops on its own (and is kept) when the disk has less than
  50 MB free, or when the capture card is unplugged. Its WAV header is
  updated every second, so the file stays playable after a power cut.
- The sound can also be heard over the network at
  `http://<device>:3000/api/capture/live.wav`, for example in VLC ("Open
  Network Stream") or with `ffplay`. It's plain 16-bit WAV with no length,
  so it plays until the stream ends. It keeps playing while recording, and
  each listener gets their own copy; one that falls about a second behind
  loses sound instead of slowing anything down. The stream ends when the
  page leaves Capture mode, the card is unplugged, or another card is
  picked; the player then has to reconnect. Outside Capture mode, or with
  no card, the address answers 409.
- The sleep timer is hidden and does nothing.

Recordings can be deleted: swipe a `capture-...` row left to show a red
Delete button, tap it, and confirm. Other audio files can't be deleted from
the page. Deleting the track that's loaded stops it first.

## How it's built

- `src/player/` - a `Player` trait with two implementations:
  - `alsa_backend.rs` - real playback, used on the actual device: decodes
    files with [rodio](https://docs.rs/rodio)'s decoder, then writes the
    audio straight to ALSA via the [alsa](https://docs.rs/alsa) crate
    (rather than through rodio's own output/`cpal` layer, which has a bug
    on this device's sound driver that silently drops audio). Plays
    through the wanted card (the USB card in Automatic mode, or the one
    picked on the page) when it's plugged in, and falls back to the Wyse
    3040's built-in speaker otherwise - see `device_watch.rs` below for how
    that's detected.
  - `device_watch.rs` - keeps the list of sound cards and says when each
    one is safe to use. Listens straight to the kernel's netlink hotplug
    broadcast (no udev - this device runs mdev), and on every sound event
    re-reads `/proc/asound/cards` rather than trusting the event's
    contents. Reading `/proc` never opens a card, so the lists never touch
    the hardware. Whether a card can record comes from
    `/sys/class/sound/pcmC<N>D0c`. A new card shows in the output and
    capture lists right away, but nothing opens it (playback switching or
    Capture mode) until it has stayed for 3 seconds if it can record, or 5
    seconds otherwise (the BlueTrm capture card resets itself about 4.8
    seconds after connecting unless something records from it); if it goes
    away during that wait, its next plug-in waits again. A card that goes away is dropped at once. Every
    change is pushed to the page straight away; there is no polling.
  - `mock_backend.rs` - in-memory only, no sound card needed. Used by tests.
    Pretends to have two capture cards, and writes a real silent WAV when a
    recording stops.
- `src/capture.rs` - Capture mode: a thread that reads the capture card,
  keeps the input level, hands the sound to the playback thread for live
  listening (with a short output buffer so the delay stays small), gives a
  copy to each network listener of `/api/capture/live.wav`, and writes the
  WAV file while recording.
- `src/state_store.rs` - saves/loads the `STATE_FILE` JSON snapshot (track,
  position, volume, loop, play/pause) used to restore playback after a
  restart. Saved on every play/toggle/restart/loop/volume change, and every
  5 seconds while playing; failures are logged and never block startup or a
  request.
- `src/sleep_timer.rs` - the sleep timer: a target Unix-ms timestamp (sent
  by the browser, which already knows the device's local time, so the
  backend never has to deal with timezones), ticked every 100ms by a
  background thread in `main.rs`. Fades the volume down over the last 2
  seconds, then pauses (only if still playing) and restores the volume.
  It then repeats: the target time is pushed forward to the same time the
  next day, so it keeps firing daily until the user cancels it. Saved to a
  `sleep_timer.json` file next to `STATE_FILE` so it survives a restart; a
  saved timer whose time has already passed (e.g. the server was down over
  it) is rolled forward to its next occurrence on load rather than firing
  late.
- `src/output_device.rs` - saves/loads the output choice (`"auto"` or a card
  id) in `output_device.json` next to `STATE_FILE`. A missing or corrupt
  file means Automatic. The capture card choice is saved the same way, in
  `capture_device.json`.
- `src/http.rs` - the web page and a small JSON API (`/api/files`,
  `/api/status`, `/api/play`, `/api/toggle`, `/api/restart`, `/api/loop`,
  `/api/volume`, `/api/sleep-timer`, `/api/sleep-timer/cancel`,
  `/api/devices`, `/api/output-device`, `/api/mode`,
  `/api/capture-devices`, `/api/capture-device`, `/api/record/start`,
  `/api/record/stop`, `/api/delete`, `/api/events`,
  `/api/capture/live.wav`), plus the PWA files (`/manifest.webmanifest`,
  `/sw.js`, `/icon-192.png`, `/icon-512.png`). Like `/api/events`, the live
  WAV stream is served from `main.rs` on its own thread; `http.rs` only
  answers it with 409 when there's nothing to stream.
- `src/events.rs` - pushes updates to every open page over
  `GET /api/events` (server-sent events), so the page never polls. There
  are four events, each carrying the same JSON as its GET endpoint:
  `status` (`/api/status`), `devices` (`/api/devices`), `capture-devices`
  (`/api/capture-devices`) and `files` (`/api/files`). A thread in
  `main.rs` checks the status every second (every 250 ms in Capture mode)
  and the file list every second; the card lists are sent by
  `device_watch.rs` whenever a card changes. An event is only sent when
  its data changed. The page counts the play position and the recording
  time itself, so they tick once a second, and only follows the server's
  when the two are more than a second apart. Any button press sends `status` and `files` right
  away, so every phone follows along. A page that connects (or reconnects)
  gets the latest copy of all four first. Each page's stream runs on its
  own thread, so it doesn't use up a request worker.
- `assets/index.html` - the whole UI: one file, inline CSS/JS, no build step.
- `assets/manifest.webmanifest`, `assets/sw.js`, `assets/icon-*.png` - what
  makes the page a PWA: an app manifest, a service worker that caches the
  page shell for fast/offline loading (never the `/api/*` calls, which
  always need the live server), and the app icon.
  The device is only reachable over plain `http://`, not `https://`, so
  browsers won't show an automatic "install this app" prompt - use "Add to
  Home Screen" from the browser's menu instead, which works the same way.
- `deploy/install.sh` - run on the device; downloads the latest release
  binary from GitHub and sets it up as an OpenRC service that starts on boot.
- `.github/workflows/build.yml` - on a pushed version tag, builds the release
  binary on a native x86_64 Alpine container (matching the Wyse 3040 exactly)
  and publishes it as a GitHub Release.

See [DEPLOY.md](DEPLOY.md) for how to get it running on the device.

## Development

This dev container is arm64 and has no sound card, so the real (ALSA)
backend can't be run or tested here - only the mock backend can. That's
enough to develop and test the web page and API. `device_watch.rs`'s
card-list logic (parsing `/proc/asound/cards`, adding and dropping cards,
and marking a card ready only if it stayed for its 3- or 5-second wait) is kept
apart from the real `/proc` and netlink and has its own unit tests, which
do run here.

```sh
cargo build
cargo nextest run          # unit tests, against the mock backend
./e2e/browser-test.sh      # drives the real UI in a browser, mock backend
```

To try the UI locally by hand:

```sh
AUDIO_PLAYER_MOCK=1 MUSIC_DIR=/tmp/music cargo run
```

then open http://127.0.0.1:3000.

Environment variables the program reads:

| Variable            | Default                        | Meaning                          |
|---------------------|---------------------------------|-----------------------------------|
| `PORT`              | `3000`                          | web server port                   |
| `MUSIC_DIR`         | `/var/lib/audio-player/audio`   | folder scanned for audio files    |
| `STATE_FILE`        | `/var/lib/audio-player/state.json` | file where playback state is saved so it survives a restart |
| `AUDIO_PLAYER_MOCK` | unset                           | set to `1` to skip real playback  |
| `AUDIO_DEVICE`      | `plughw:CARD=Device,DEV=0`      | ALSA device sound is played through in Automatic mode when the USB sound card (card id `Device`) is present (see `aplay -l` for card names) |
| `AUDIO_DEVICE_FALLBACK` | `plughw:CARD=rt5672,DEV=0`  | ALSA device used instead when the wanted card isn't plugged in (the Wyse 3040's built-in speaker) |

Supported audio file types: `.mp3`, `.wav`, `.flac`, `.ogg`.
