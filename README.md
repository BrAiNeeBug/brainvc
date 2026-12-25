# **🧠BrAiNVC | CBF Data Transmission** `v9+`

**Optical + acoustic data link** – turn any file into a stream of pixel frames (or sound), show it on a screen, put it into a video or an audio file, and read it back from a screen, a video file, a camera or an audio file. Every file is scrambled (**CBF-Crypt**) with its own random key, and optionally encrypted with a password (AES-256-GCM).

[![Web v9+](https://img.shields.io/badge/Web_v9%2B-4cd98a?style=for-the-badge)](https://braineebug.github.io/brainvc/brainvc.html)
[![How to](https://img.shields.io/badge/▶_How_to-a2d38a?style=for-the-badge)](https://www.youtube.com/watch?v=UhubciVsYZs)
[![Status](https://img.shields.io/badge/status-experimental-ffb454?style=for-the-badge)](#-components)
[![Use](https://img.shields.io/badge/use-private_%2F_non--commercial-lightgrey?style=for-the-badge)](#️-disclaimer--usage-restrictions)

## Transmission Speed

| Benchmark | Resolution | Data-FPS | RS (K/M) | Speed | Data-Size | Time |
|---|---:|---:|---:|---:|---:|---:|
| 4K Test 1 | 4K | 8 | — | 3.50 Mbit/s | 105 MB | 4 min |
| 4K Test 2 | 4K | 12 | — | 6.18 Mbit/s | 3.09 MB | 4 sec |
| YouTube ISO | 2K (1440p) | 50 | 16/4 | **8.78 Mbit/s** | 530.46 MB | 8:03 min |
| YouTube MP3 | 2K | 60 | 20/4 | **11.63 Mbit/s** | **697.59 MB** | 8 min |
| **Quantum Future (theoretical)** | **8K** | **60*** | **20/4*** | **177.6 Mbit/s*** | **~10.66 GB*** | **8 min*** |

\* Theoretical projection, not yet tested. Assumes 16× the measured 2K data capacity at 8K, with proportional grid scaling and unchanged decoding efficiency.

## IMPORTANT
> **Please use the current web version (v9 or newer).** Older versions are kept in the `old/` folder to read old videos and audio. Versions are **not compatible with each other**: v9+ still reads public (key-less) streams of v7 and v8, but anything older, and every password-protected stream made before v9, needs the matching old version – and old versions cannot read v9+ material (see [Components](#-components)).
> BrAiNVC is **not safe** and still in **test mode** – please follow the [restrictions](#️-disclaimer--usage-restrictions) below. Really.

[What it does](#-what-it-does) · [Quick start](#-quick-start) · [CBF-Crypt](#-cbf-crypt-scrambling--key) · [A-Link](#-a-link-acoustic-data-link) · [FSK](#-fsk-decoder--encoder-old-tapes-modems-rtty) · [Player](#-player-live-and-standalone) · [Toolz](#️-toolz-zip-and-record) · [Test Lab](#-test-lab) · [Layout](#-layout) · [Components](#-components) · [Disclaimer](#️-disclaimer--usage-restrictions)

---

## ✨ What it does
- **Encode** a file into pixel frames (header, CRC16, Reed-Solomon error correction)
- **Show** the frames on a screen or **export** them as a video file
- **Scan** them back live from a screen, a video file, a **video link** or a camera
- **CBF-Crypt** – every file is scrambled with its own random key, so **the same file never produces the same video twice** and you cannot tell from the noise what is being sent. An optional password adds **AES-256-GCM encryption** of the file and locks the scrambling (PBKDF2). Details in [CBF-Crypt](#-cbf-crypt-scrambling--key)
- **A-Link** – the same frames as sound: create **WAV, MP3 or WebM/Opus** files and read them back
- **FSK decoder / encoder** – on the Audio pages the Decoder / Encoder switch turns the Audio tabs into a plain serial-data modem for old tapes, modems and RTTY (Kansas City, Atari, Bell 103, V.21, Bell 202, ITA2), see [FSK](#-fsk-decoder--encoder-old-tapes-modems-rtty)
- **A-Link live input** – listen through a **microphone** (webcam mics included) or the **audio of a shared screen / tab** and decode while it arrives: level, spectrum, raw frame bytes (hex), frame counters and clock tracking. No sound is played back
- **Small videos** – the Auto bitrate adapts to the data rate, so video files stay small
- **Big files** – 32-bit frame counters, no more 65 535-frame limit
- **Auto-detect (RX/TX)** – the sender shows a small *announce frame* before every pass (grid, K, M, file size, data rate, **file name and type** and a **SHA-256 checksum**). The receiver reads it and sets its Format by itself, so nothing has to be typed in. Your own Profile / Grid / K / M values are **not** overwritten by this – the receiver shows what it currently uses ("Receiver uses": 🌚 = taken from the sender, 🌑 = your own values), and your values stay in use for sending, A-Link and the Test Lab. The readable logo screen shows it too: with **RX/TX on** it carries the **version** (e.g. `v9.3`) and a **lock** – 🔓 open = public, with the format (grid, K, M, frames/s) in small letters below; 🔒 closed = key set, then only version and lock are shown. With **RX/TX off** nothing is announced at all
- **Grid, K and M for experiments** – besides the presets (96x54 up to 512x288) the Grid field has **Custom…**: type a width (a multiple of 32, 64 to 960 cells) and the height follows at 16:9. **K goes up to 128 and M up to 32**, so a group can carry up to 128 data frames or survive up to 32 lost frames. A line under the Format box shows what the format carries: bytes per frame, net bytes after parity and the net data rate at the chosen frame rate. Finer cells carry more data per frame but need a sharper picture and a higher bitrate (the automatic video bitrate is capped at 32 Mbit/s, cells are 1920 / width pixels wide in the exported video), so try step by step. A K above 64, an M above 8 or a grid above 192x108 should be used with this version on both sides.
- **File name + verification** – the announced file name (with extension) is shown while receiving and used for the download. When the file is complete, its SHA-256 is compared with the announced one: *SHA-256 matches* or a red *does NOT match* warning. Names from the air are sanitised (no paths or special characters); names longer than 27 bytes are shortened, the extension stays
- **Format profiles** – ready-made Grid / K / M presets (*Default*, *Safe*, *Slow*, *Fast*, *Faster*, *Turbo*) as a starting point; change the values afterwards and the profile switches to *Custom / manual*, which remembers your own values. The selected profile is remembered. **Your own profiles:** the 💾 button next to *Profile* saves the current Grid / K / M **and the export settings** (Optical Send: speed, video frame rate, file repeats, quality, video size; Audio: all A-Link settings incl. format, sample rate, codec bitrate and *Verify*) under a name. Selecting such a profile sets them all again; older profiles and the original ones only set Grid / K / M and leave your export settings alone. An existing name is overwritten (the original profiles too); the 🗑 button deletes the selected profile (originals as well). **Reset profiles** on the About page brings back exactly the profiles of the website: your own are deleted, deleted originals return and changed ones are restored. *Reset settings* keeps your profiles
- **Test Lab** – repeatable **Transport Tests** (Optic loopback and A-Link modem, optionally through a real video or audio codec) with 1 / 10 / 100 MB test data, several runs, a bit-exact integrity check and CSV / JSON export, plus **Input Tests** for a real microphone or tab-audio input. The Transport Tests need no camera, microphone or second device
- **Toolz (ZIP, Record, Player, Password generator, Frame dedup)** – the **Toolz** tab also holds a [password generator](#-password-generator-brain-gen-v4) (BrAiN-GEN v4, can fill the CBF-Crypt key) and a [frame dedup](#-frame-dedup-experiment) experiment. It packs several files into one ZIP, unpacks ZIPs again and records audio or video from the microphone / camera and plays media files with its own [player](#-player-live-and-standalone), completely in the browser (nothing is uploaded) and without loading the files into memory. The last packed ZIP or recording is offered by both Send tabs (**Use packed ZIP** / **Use recording**), so a phone without a ZIP function can bundle files and send them in one go. Details in [Toolz](#️-toolz-zip-and-record)
- **Player (live + standalone)** – one built-in player plays **audio and video**: live while a file is still being received (block by block, depending on the file type) and as a normal media player with a playlist for your own files. Live in the Receive tab, full media player with a playlist in Toolz. Details in [Player](#-player-live-and-standalone)
- **Simple navigation** – a header switch picks **Optical**, **Audio** (A-Link), the **Lab** (Test Lab) or **Toolz** (ZIP and record). On the Optical, Audio and Lab pages the **Format bar** is the same: Profile, Grid, K, M, **RX/TX**, **CBF-Crypt** and "Receiver uses", with **Reset tab** and **Receive / Send** in its title bar. On the Audio pages it also has a **Decoder / Encoder** switch: *BrAiNVC* (A-Link) or *FSK*. Works well on a phone too
- **Collapsible boxes** – every box can be folded away, and BrAiNVC remembers which ones are open
- **Fast** – the data rate can be as high as the video frame rate, e.g. a 30 fps video carrying 30 data frames per second
- **Your own layout** – the **🪛** button in the header (Layout mode) lets you drag and resize every box and saves the arrangement in your browser


## 🚀 Quick start

1. Open **[BrAiNVC](https://braineebug.github.io/brainvc/brainvc.html)** in your browser.
2. Header switch **Optical**, then **Send** in the Format bar: pick a file and choose **Video file** or **Screen**. Changing Grid, K, M or the speed updates the chosen file right away. On the Receive side, the Exact / Play switch and the play speed also take effect on the running video file without loading it again. With Screen, the beacon (logo, then 3-2-1) runs first, so you have time to start the receiver and align it.
3. **Receive** in the Format bar: pick the **Source** in the dropdown (screen / window, camera, video file or video link) and press **Start**; then let it decode. A **video link** must point straight to a file (.mp4 / .webm) on a server that allows other sites to read it (CORS); YouTube and other video pages cannot be read, and exact mode needs a server that allows seeking. The format is taken from the sender automatically (the **RX/TX** switch in the Format box); you can switch that off and set Grid, K and M by hand. Then the sender does not announce its format either, so both sides need the same values.
4. *Optional – password:* tick the encryption confirmation on the **About & disclaimer** page, then enter a key in the **CBF-Crypt** field (sender and receiver need the same key). Empty means *public*: the file is scrambled, but anyone with BrAiNVC can read it.
5. Header switch **Audio** (A-Link, optional): on **Send** pick a file and press *Create audio* (default profile: WAV, lossless), or choose another profile and format first. A built-in player right below lets you listen to the result or play it from the speaker to another device. On **Receive** load the audio file, or listen live with *Live input*.
6. **Test Lab** (optional, the **Lab** button in the header): choose transport, codec, file size and number of runs, then press *Run benchmark* to check that your settings transfer the data bit-exactly. To test a real microphone or tab-audio input use *Input Tests*.
7. **Toolz** (optional, the **Toolz** button in the header): *Add files…*, *Create ZIP*, then go to **Send** and press **Use packed ZIP** to send the bundle. The same tab unpacks ZIPs again.


## 🖥️ Performance
- Optical mode needs a reasonably fast graphics card for large grids and resolutions
- The Website have to be loaded "Online" from ~Github otherwise you dont have 100% performance (lame codec)

### Hardware
- The video is created and read with the browser's video encoder and decoder (WebCodecs), which run on the GPU's hardware video engine where the browser offers it. At large grids and at 2K / 4K this is the heavy part.
- **Rough experience** (author's own observation, not a benchmark): on a GTX 970-class card a 480 grid in HD uses about half of the GPU; 2K and 4K are the end of the line there. A card like an RTX 3060 or better carries on. Treat the 970 as a rough minimum.
- Without a hardware video encoder / decoder the browser falls back to the CPU, and high resolutions become slow.
- Scrambling, error correction and the scanning of the frames run on the CPU and are noticeable too: on an i7-4770 the load is around 25-50 % at normal settings. Very large grids have not been tried there and may well reach 100 %.
- Smaller grids and the default profiles are far less demanding, and **A-Link (audio)** has no video part at all.

## 🔐 CBF-Crypt (scrambling & key)

*CBF = ClaudeBrainFrame.* Two layers, both built in and both free in speed (about 0.3 ms per frame):

**1. Every file is scrambled – always, with or without a key**
- A new random 32-bit key is made for every file or video. Every frame derives its own seed from it and carries that seed in the clear (the first 4 bytes = 32 cells of the frame).
- With the seed the receiver rebuilds, for that frame only, a **cell shuffle** and a **whitening mask**. Header, payload and CRC of the frame sit inside the scrambled part, so the picture looks like noise and **every video looks different** – even for the same file and the same settings. (Think of the analog pay-TV scrambling of the old days.)
- **Why:** without the scrambling the structure of the file shines through the signal: an MP3 inside the stream could be recognised as music in the noise (patterns of the audio data would be visible / audible in the picture or sound). With it the data looks and sounds like random noise, whatever the file is, so you cannot see or hear what is running.
- Because every frame is self-contained, a receiver can start at any frame, no announce frame needed.
- The announce frame and the A-Link header carry the random key in the clear and scramble everything else (grid, K, M, size, file name, checksum) with it.
- Cost: 4 bytes per frame (about 0.15 % of the capacity at 192×108).

**2. Optional password – the CBF-Crypt field**
- **Empty = public.** The random key is sent in the clear: anyone with BrAiNVC can read the file. It is only obfuscation.
- **With a key** two things happen, with two independent keys: the file is **encrypted with AES-256-GCM** (the browser's Web Crypto), and the frame scrambling is locked with the password. The password goes through **PBKDF2-HMAC-SHA256** (600 000 rounds, fixed app salt, because the receiver needs the key before it can read a single frame). From the result two keys are made with HMAC and a label: one for the scrambling (shuffle, mask, header), one - together with a random 16-byte salt per file - for AES. So the AES key is unique for every file, and the layers never share a key. Without the same key the frames cannot be read at all.
- **Container:** every transfer, public or with a key, starts with a small container *inside* the frames: `BVC4`, a flag, and the **SHA-256 of the file** (public), or a random salt followed by AES-GCM blocks of 64 KiB that hold the checksum and the file (with a key). The checksum is therefore always there, also with RX/TX off, and with a key it is encrypted too. File name and format (RX/TX on) still travel in the announce frame / A-Link header.
- **Needs a secure page:** AES and PBKDF2 come from Web Crypto, which works on https, localhost and local files. If it is missing, a typed key is refused and nothing is sent unprotected.
- A small **marker** tells the receiver that a key is needed (bit in every frame, announce frame version 3, A-Link header `BV5`). The receiver then says *key protected* instead of failing silently, and *key does not match* for a wrong key. Public files stay readable whatever is entered.
- The field shows its state with a symbol: **🔓** public, **🔒** key set, **⚠️** key set but *weak*. Keys under 8 characters are weak – the protection depends on the key length, because a short key can be guessed offline. While you type, the border of the field turns **red** for 1 to 7 characters and back to normal from 8.
- **Encryption confirmation:** some countries restrict or forbid the use of encryption. The CBF-Crypt field therefore stays switched off until you tick *"I confirm that I am allowed to use encryption where I live"* on the **About & disclaimer** page. The choice is remembered in your browser.
- **Saved keys (optional):** the 💾 button saves the current key under a name, a drop-down then lets you pick it again, and the About page lists them with *Remove* and *Delete all saved keys*. Saved keys are stored **in plain text in your browser** – do not save keys that must stay secret from other users of the computer. *Reset settings* keeps them.

> [!WARNING]
> The building blocks (AES-GCM, PBKDF2, SHA-256) are standard, but the **way they are put together is home-made and not audited**. Known limits: the PBKDF2 salt is fixed (identical passwords give identical stretched keys, and a guess can be tested against the scrambled frames, so the password is the whole protection - use a **long random one**, 32 characters from a password manager is fine), the file name in the announce frame is protected by the scrambling layer only, and a 31-bit seed field per frame means the same seed can repeat after roughly 46 000 frames (about 120 MB) in one file (harmless for the AES layer, which has its own per-file key). Do **not** rely on BrAiNVC for anything that really has to stay secret - see the [security notice](#-security-notice). If you need that, encrypt the file with an established tool (AES-256 / age / GPG) before sending it.

## 🔊 A-Link (acoustic data link)

A-Link uses the same frames, CRC16 and Reed-Solomon recovery as the optical link, but sends them as 2-FSK or 4-FSK tones.

- **Formats:** WAV (lossless), MP3 and WebM/Opus, for creating and for reading. MP3 encoding loads the *lamejs* library from a CDN once, so it needs an internet connection the first time.
- **Self-describing:** a fixed 1200 baud preamble (sync word plus all settings, file name and a short checksum) leads into the data, so the receiver finds the start and the settings on its own, even when a codec delays the signal. You only set values on the sending side. The preamble content is scrambled with the random key of the file, or protected by your [CBF-Crypt](#-cbf-crypt-scrambling--key) key.
- **File name and checksum:** the header always carries the SHA-256 checksum, so every finished file (offline or live) is verified. The **RX/TX** switch in the Format box decides whether the file name and type are sent too; with it off only the checksum is sent and the download is named *brainvc-restored.\<ext\>*.
- **Settings:** (the *Settings* box) baud, lowest tone, tone spacing, 2 or 4 tones, level, sample rate, codec bitrate and profiles. Frame size, K and M come from the shared **Format** panel.
- **Verify after creating:** finished MP3 and WebM files are decoded again at once, so you see immediately whether the settings survive the codec.
- **Live input:** pick *Microphone / line in* or *Screen or tab audio* (tick "Share tab audio" in the browser dialog) and press *Start listening*. Start the receiver before the sender, because the preamble at the beginning is needed. Echo cancellation, noise suppression and auto gain are switched off. You see level, spectrum with the tone positions, the link settings read from the header, good / bad frames, Reed-Solomon progress, the tracked clock offset between the two devices and the raw bytes of the last frames. *Keep recording* lets you save the capture as WAV. Over the air use low rates (about 600–1200 baud, 2 tones).


## 📼 FSK decoder / encoder (old tapes, modems, RTTY)

On the two Audio tabs the Format box has a **Decoder** (Receive) / **Encoder** (Send) switch: **BrAiNVC** is the A-Link above, **FSK** is a plain serial-data modem that is independent of A-Link (no preamble, no frames, no Reed-Solomon). In FSK mode the BrAiNVC-only fields (Profile, Grid, K, M, RX/TX, CBF-Crypt) are hidden. *Pulse* is the C64 tape, see the next section.

- **Presets:** Kansas City 300 baud, BBC Micro / Acorn 1200 baud, Atari 400/800 cassette, Bell 103 (originate / answer), V.21 (low / high channel), Bell 202, RTTY 45.45 baud (ITA2 / Baudot). Or set mark and space tones, baud, data bits, parity and stop bits yourself; *Swap tones* helps with recordings that are the other way round, *Invert data bits* with text that only becomes readable when every data bit is flipped (the status line points it out).
- **Decoder:** microphone / line in, screen or tab audio, or an audio file (WAV is best, MP3 smears the tones). The result is shown as text, hex or **Screen**, with a download of the raw bytes (`.bin`) or the text. *Screen* is for tapes that send whole text screens (Dorsett / Atari courseware): a 4 byte header starts a new page, bytes from `0xA0` up are inverse video (shown as `⟦heading⟧`, picture fill as blocks), long runs of zero bytes are waiting time for the voice track (shown as `⏸ 4.7 s`). The tape format of the old computer (BASIC program, header, checksum) sits inside the byte stream. For stereo tapes (data on one track, speech on the other) **Channel: Auto** picks the track that sounds like two clean tones, and **Tape speed: Auto** finds a wrong tape speed (up to about 14 %) by trying a range of speeds. **Tape wobble** (on for the tape presets) follows wow and flutter by tracking the bit time from character to character. A loaded file is decoded again whenever a setting changes. A file with **several tape sides** or long pauses is split into **parts**: stretches of hiss or the tape flip between the sides decode to junk and are left out, the *Part* box shows one part or all of them, *Split at pauses* sets how long a pause has to be, and *All parts as ZIP* saves every part as `.bin` and `.txt`.
- **Encoder:** a file or typed text becomes a WAV with lead-in tone, optionally verified by decoding it again. Decoder and encoder share their settings, so a preset can be tested without a real tape.

## 🕹️ C64 tape (Pulse)

The **Pulse** entry of the Decoder / Encoder switch (Audio tabs) reads and writes **Commodore 64 tapes** (Datasette, the KERNAL format of `LOAD` and `SAVE`). It is independent of A-Link and of FSK.

- **Decoder:** a recording of the tape (WAV is best, stereo files are tried on both channels), live input from a Datasette or cassette player into line in, or a **.tap** file. The result is a list of the programs with name, type (BASIC or machine code), address range, size and checksum state, each with **Download .prg**; sequential text files come out as **.seq**. *All programs as ZIP* saves everything, *Download whole tape as .tap* gives the pulse recording corrected for the tape speed (for emulators such as VICE and tape hardware).
- **Robust:** the length of the short pulse is followed through the whole tape (tape speed and wow do not matter), both edge directions are measured and the better one is used (recordings with the other polarity), and every block is recorded twice on a tape: a damaged byte is taken from the second copy, a parity error tells which one.
- **Encoder:** a `.prg` (or any file plus a load address) becomes a **WAV** and a **.tap**: leader, header block and data block, each twice, with checksums, PAL or NTSC timing, a long (real) or short leader and an *Invert signal* switch for adapters that invert. *Verify* decodes the audio again and compares the program.
- **Not read:** tapes with a turbo loader (most commercial games) use their own pulse formats.
- **Not tested on a real C64 yet.** The format follows the documentation, the decoder and the encoder agree with each other and with the pulse lengths and block layout described there. `hello-c64.prg`, `.tap` and `.wav` are a small test program (`10 PRINT "HELLO FROM BRAINVC"`, `20 GOTO 10`). If the C64 does not find the program from the WAV, try *Invert signal* and a lower level.

## 🎬 Player (live and standalone)

The built-in player is one module that is used twice. The **Receive** tab has the simple version: it plays a file **while it is still being received** and then keeps the finished file, one file at a time, audio or video. The **Toolz** tab has the full **media player** with a playlist for your own files, independent of any transfer.

**Live while receiving.** The receiver rebuilds the file group by group (a group is the unit of Reed-Solomon recovery) and feeds each finished group to the player in order. How it reacts to a missing group depends on the file type:

| File type | Live? | If a group is missing |
|---|---|---|
| MP3, AAC (ADTS) | yes | skipped after about 3 s (the stream resynchronises); the status line counts the skipped groups and tells when a later pass has filled them in, so the finished file is complete |
| WAV (8 / 16 / 24-bit PCM or float, mono / stereo) | yes | silence of the same length, so the timing stays right |
| WebM (VP8 / VP9 / AV1 with Opus / Vorbis, audio or video) | yes | waits for the next pass (a WebM cannot skip data) |
| Fragmented MP4 / M4A (H.264 + AAC) | yes | waits for the next pass |
| ordinary MP4 / MOV, Ogg, FLAC, MKV, AVI | no | saved, and played after the transfer if the browser can play it |

- **Visualizer:** while audio plays, a spectrum (48 bars with falling peak marks) moves under the player. A video shows its picture instead. (There is one more thing when the music has stopped for a moment ...) In Toolz it works in every browser. In the Receive tab it only listens along (so live playback is never touched) and needs a browser with `captureStream` (Chrome, Edge, Firefox); without it the bars stay away.
- The **pre-buffer** field sets how many seconds are collected before playback starts; if the buffer runs dry the player pauses and refills it, so it does not stutter. The status line shows which codec is streamed and, for files that cannot be streamed, why.
- The codecs are read from the first group, so a file is streamed with the right settings (for example VP9 + Opus, or the H.264 profile and level).
- A finished transfer replaces the content of the player. It starts playing in live mode unless it was already played live; if the browser cannot play it, the receiver status line says so.
- **Video size (export):** *Video size* sets the width of the exported video: 640 to 3840 px (360p up to 4K) or **Custom width** (160 to 3840). A cell is `floor(width / columns)` whole pixels, shown in the status line (for example 3 px at 640 columns in Full HD, 6 px in 4K). Big grids need a big video (4 px per cell or more is safe, under 3 px is marked red); small grids can use a small one for a smaller file. The H.264 level is chosen to fit the size, *Quality* has a 64 Mbit/s step, and the Test Lab's optical video test uses the same setting.
- **Scan detail (receive):** *Full* reads the code area at its real resolution, which big grids (over 256 columns) and HD video need. *Fast* shrinks it to 1280 px wide: less work for a low-end PC, fine for grids up to 256 columns. For small grids both behave the same.
- **Keep the receiver tab visible.** Browsers send no video frames to a background tab, so the optical scanner (and the *exact* file mode) pauses there; groups go missing and the live audio skips like after a lost group. Use a separate window next to your other window (a window hidden behind another one counts as background too). The tab title shows ⏸ while it is in the background, and after you return the stats line says how long the scanner was paused. A-Link (audio) keeps running in the background.
- **Seeking after a live transfer:** when the file is complete while the live stream (MP3, AAC, WebM, MP4) is still playing, the player carries on with the finished file at the same position, so you can skip around (there can be a very short pause at that moment). WAV streams are not switched.
- **End time while receiving:** for MP3 the player shows the expected total length right away (exact from the Xing / Info tag, otherwise from the bitrate, so VBR files without that tag can be off), and the stats line shows it as *length ≈ m:ss*. It is a promise only for the time display: you can only jump within what has already been received.
- The live stream needs the browser's MediaSource (MP3, AAC, WebM, MP4) or WebAudio (WAV). iPhone Safari has no classic MediaSource, so there only WAV streams live and everything else plays after the transfer.

**As a normal player (Toolz).** *Open media…* (or drag and drop files onto the player) builds a list: click a name to play it. *Prev* / *Next*, *Repeat* (off / all / one), *Shuffle* and a speed selector (0.5x to 2x) are there, and × removes a file. What plays depends on the browser: MP4 (H.264 / AAC), WebM, MP3, M4A, AAC, WAV, FLAC and Ogg / Opus are usual; MKV, AVI and some HEVC files are not. A file the browser cannot play gives a clear message instead of a black picture. Starting one of the two players (Receive or Toolz) pauses the other.

## 🗜️ Toolz (ZIP, record and more)

The **Toolz** tab works on its own, without the data link: it is a small ZIP packer and unpacker that runs entirely in your browser. It also holds a **Record** box (below), a **Player** (see the Player section above), a **Password generator** and a **Frame dedup** experiment.

**Pack ZIP**
- *Add files…* can be used several times (handy on a phone, where the picker shows one folder at a time); *Add folder…* (desktop browsers) and drag & drop work too. Single entries can be removed with ×, *Clear* empties the list.
- Status and progress sit **above** the file list (so you see them on a phone): importing a big selection (e.g. 1000 files) shows *Importing n / total*, packing shows *Zipping file n / total*.
- *ZIP name* is optional; without it the name is made from the date and time (or the file name, for a single file).
- **Deflate where it helps** compresses text-like files with the browser's built-in deflate and keeps the result only if it is smaller. Music, video, images, PDF and archives are stored as they are, which is fast. Switch it off to store everything.
- The ZIP is built as a lazy Blob (headers plus the original files), so even a bundle of about 1 GB is not read into memory while packing.
- *Download ZIP* saves it. The last packed ZIP also stays available for sending until you reload the page.

**Send tabs**
- The Send tab tells you when a file does not fit: the *Video export* box shows the expected video length and size (up to 4 GB per video, and the whole video is kept in memory), and a red message appears if the file is too big for one video or for the browser's memory. A-Link checks its audio memory the same way. Then send the data in several smaller ZIPs.
- Next to *File to send* (Optical and A-Link) the button reads **ZIP / record…** as long as nothing is prepared – it opens the Toolz tab. After packing it reads **Use packed ZIP**, after a recording **Use recording**; either loads the latest file as the file to send.

**Record**
- *Source*: **microphone / line in** (with a device list, so webcam microphones and line in work too), **camera** (front or back) or the **screen** (the browser asks for a tab, a window or the whole screen; tick *Share audio* in that dialog to get the sound; *Stop sharing* in the browser ends the recording). Screen recording needs a desktop browser (phones and tablets usually cannot share their screen from a web page).
- *Record*: **audio only**, **video only** or **video + sound**. The screen can give only its sound (for example the music of a tab as an MP3); the microphone records audio only, the camera video with or without sound. For the screen the microphone can be **mixed in** with the screen sound (*Mix in the microphone*).
- *Format* and *File extension*: for audio **MP3** (made in the page, needs an internet connection once to load its encoder), **WAV** (uncompressed, 16 bit), **WebM / Opus**, **Ogg / Opus** and **MP4 / AAC**; for video **WebM (VP9 or VP8)**, **MP4 (H.264)** and **Matroska (MKV)**. The browser only offers what it can record. The extension is chosen separately where several fit (for example `.webm` or `.weba`, `.ogg`, `.opus` or `.oga`, `.m4a` or `.mp4`).
- *Quality* (small / medium / high / best) sets the audio bitrate (32 / 64 / 128 / 192 kbit/s) and the video size and bitrate (240p / 480p / 720p / 1080p) – small files are much faster to send. *Sound* switches the echo cancellation and noise filter off for music and line in.
- While recording the page shows the elapsed time and the file size, a level bar and the same **spectrum visualizer** as under the players (with Pac-Man when the sound stops); the camera also has a live preview (the screen has none, it would only show itself). *Stop recording* ends it.
- The result is played back right there (audio or video player). *Download* saves it, *Add to ZIP list* puts it into Pack ZIP, and the Send tabs offer it as **Use recording**.
- The format is chosen by the browser: WebM (Opus / VP9) in Chrome, Edge and Firefox, MP4 / M4A in Safari. Needs microphone / camera permission and an https page.

**Unpack ZIP**
- Choose a ZIP (or *Use packed ZIP*): the files are listed with their sizes. *Save* extracts one file, *Save all* all of them, each checked against its CRC32. A damaged file is reported instead of being saved silently.
- Folders are flattened, because a browser download has no folders.

**Limits**
- No ZIP64: a single file and the whole ZIP must stay below 4 GB. No passwords and only the methods *stored* and *deflate* – the usual ones.
- Needs a current browser (Chrome, Edge, Safari 16.4+ or Firefox 113+ for deflate; without it everything is stored).
- Sending big files is slow: the A-Link manages only a few kB per second, and the encoder loads the file to send into memory, so very large bundles can exhaust the RAM of a phone. Test with a small ZIP first.



## 🔑 Password generator (BrAiN-GEN v4)

A deterministic password generator in Toolz: **the same input, PrivateKey and counter always give the same password**, so nothing has to be stored. It is the v4 algorithm of the standalone [BrAiN-GEN](https://github.com/BrAiNeeBug/BrAiN-GEN) 4.1 (PBKDF2-SHA256 with 600,000 rounds, then an HMAC-SHA256 stream; the older v2 / v3 modes are not included) and gives identical passwords. Everything runs in your browser, nothing is uploaded.
- *What is the password for?* (for example `myWifiRouter`, case is ignored), *PrivateKey* (your master secret), *Length* (8 to 64), *Special characters* (only printable ASCII symbols are used, empty = none) and *Counter* (raise it to get a new password for the same input).
- *Use PrivateKey* off makes a shareable password that anyone who knows the input can calculate.
- *Remember key* keeps the PrivateKey encrypted in this browser (IndexedDB, non-extractable key); switching it off forgets it.
- The result stays hidden: **Show (5 s)**, **Copy** (the clipboard is cleared after 30 seconds) or **Use as CBF-Crypt key**, which puts it into the CBF-Crypt field of the format bar (needs the encryption confirmation on the About page). *Clear* wipes it from the page.

## 🎞️ Frame dedup (experiment)

A lossless video experiment in Toolz: every frame gets a SHA-256 checksum, identical frames are stored only once and referenced by index in a small container (`.bdv`). Pick a video, set FPS, width and the frame format (PNG, WebP lossless / lossy, JPEG), press *Compress* and see the frames, duplicates and the saved size; the result is verified frame by frame (bit-exact for the lossless formats). *Download .bdv* saves it, *Open .bdv* plays one again, and a second player shows only the removed duplicates. It pays off for screens, slides and animations with long still parts, and fits BrAiNVC, whose optical frames repeat several times in a row. Camera footage has hardly any exact duplicates.

## 🧪 Test Lab

### Transport Tests

Local benchmarks with reproducible test data, checked byte for byte.

- **Optic** runs the real frame encoder, cell decoder, CRC check and Reed-Solomon assembler in software. With **Optic video** set to *MP4 (H.264)* or *WebM (VP9 / VP8)*, every frame also goes through the browser video encoder and decoder (30 fps, auto bitrate) before the check. The encoded stream is decoded directly; the container file is only built to report its size. Use small test sizes for this.
- **A-Link** creates and demodulates the real FSK signal. With **A-Link codec** set to *PCM* it is measured before any encoding; *WAV*, *MP3*, *WebM / Opus* or *As in A-Link settings* encode the signal, decode it again like the receiver and then compare. WebM/Opus is encoded in real time, so keep the size small.
- Results show time, rate, frames, CRC errors, Reed-Solomon repairs, codec and pass/fail, and can be exported as CSV or JSON.
- The Transport Tests use your own Format values (not the ones taken from a sender) and the baud, tone, level and sample-rate values of the A-Link *Settings* box. Note that A-Link builds the whole PCM signal in memory, so 100 MB can need several GB of RAM – use one run and test Optic first.

### Input Tests

Checks a real audio input (microphone / line in, or screen / tab audio):

- **Monitor input** shows level, spectrum and how far each tone stands out of the noise.
- **Run input test** plays a test signal made from your A-Link settings (or you play it from another device), records it live, decodes it and compares it byte for byte (256 B to 16 KB). The result is added to the *Test Results* table.


## 🧱 Layout

Press the **🪛** button in the header, then drag a box to move it or drag its corner to resize it. **Undo changes** takes back everything you moved since you pressed 🪛, **Done** leaves the edit mode. The full **Reset layout** (back to the default arrangement) is on the About page. This works in all tabs, including the Test Lab and Toolz. Boxes can also be folded with their title bar (open / closed is remembered per box). Each tab keeps its own arrangement, so boxes no longer jump around when the video window or a status text changes size. The **Format box** is placed per tab as well (Receive, Send, Audio Receive, Audio Send, Test Lab), so you can move other boxes above, beside or below it.

**Reset tab** in the title bar of the Format box resets the Format values and the settings of the tab you are on; **Reset settings** on the About page resets everything (your box layout, saved keys, profiles and the encryption confirmation are kept). **Reset profiles** has its own button there.


## 🧩 Components

| Part | Purpose |
|---|---|
| `brainvc.html` | Web edition (v9+) – live scanner, encoder, video export, A-Link audio (files and live input), FSK decoder / encoder, C64 tape decoder / encoder, CBF-Crypt, audio / video player, Toolz (ZIP, record), Test Lab. |
| `old/` | Older versions (v8 and earlier). Use them to read material made with those versions; v9+ is not compatible with them (see the note at the top). |

---

## ⚠️ Disclaimer & Usage Restrictions

**BrAiNVC is an experimental hobby project, provided AS IS, without warranty of any kind.** Use it at your own risk; the author is not liable for damages or data loss, as far as the law allows.

### 🔒 Security Notice

The encryption uses standard building blocks (AES-256-GCM, PBKDF2, SHA-256), but the way they are combined has not been audited. Anyone who can see or record the screen or sound can record the stream. Do not use BrAiNVC for anything that must stay secret; encrypt such files with an established tool first.

### 🔐 Encryption

CBF-Crypt is optional and switched off until you confirm that you are allowed to use encryption where you live. Some countries restrict or prohibit the use, import or export of encryption. You are responsible for following the laws that apply to you.

### 📄 Use

Free for private, non-commercial use. Companies, institutions and authorities: please ask the author first.

---

# Application & Documentation Security Audit 9.1

**Scope:** `brainvc.html` and `README.md`  
**Review type:** Preliminary source-code and documentation review  
**Status:** Experimental hobby project  
**Security rating:** Not certified / no independent security rating

## 1. Executive Summary

BrAiNVC v9+ combines two different layers:

1. **CBF-Crypt:** Custom frame scrambling and password-dependent frame protection.
2. **AES-256-GCM:** Actual encryption of the file contents using the browser's Web Crypto API.

This separation is important. CBF scrambling alone is not encryption and must not be treated as confidentiality protection. When password protection is enabled, AES-256-GCM provides the primary confidentiality and authenticated-encryption layer.

The architecture uses established cryptographic primitives, but the complete implementation and the way these components are combined have not undergone independent security review.

**Overall assessment:** A technically interesting experimental design with a reasonable cryptographic foundation, but not yet suitable for security-critical use.

## 2. Positive Security Features

- AES-256-GCM is provided by the browser's native Web Crypto implementation.
- PBKDF2-HMAC-SHA256 is used for password-based key derivation, with 600,000 iterations.
- AES and CBF use separately derived keys.
- Each encrypted file receives a random 128-bit salt for AES key derivation.
- AES-GCM uses 128-bit authentication tags.
- Data is encrypted in 64 KiB blocks.
- The final block is marked through authenticated additional data (AAD).
- SHA-256 is used to verify the reconstructed file.
- Encryption is refused when the required Web Crypto functionality is unavailable.
- The application prevents sending a file while a newly entered password is still being derived.

These are useful design decisions. In particular, AES-GCM means that the file contents are not relying on the secrecy of the custom CBF scrambling algorithm.

## 3. Findings and Remaining Risks

### Finding A – Fixed PBKDF2 Salt

**Severity: Medium**

The current implementation uses a fixed application salt:

`BrAiNVC-v4-key`

This means identical passwords produce identical PBKDF2-derived master keys.

Consequences:
- Password guesses can be tested offline.
- Identical passwords reuse the same derived master key.
- Precomputation can be reused across files and transfers.

The per-file random AES salt still produces different AES keys for different files, assuming the random salts differ.

**Recommendation:** Introduce a versioned protocol with a unique, randomly generated PBKDF2 salt. The receiver would need access to this salt through a carefully designed bootstrap mechanism before decoding protected frames.

### Finding B – Random Number Generator Fallback

**Severity: Medium**

The CBF `randomKey()` function falls back to `Math.random()` if `crypto.getRandomValues()` fails.

`Math.random()` is not a cryptographically secure random-number generator.

This fallback affects the random CBF scrambling key. The AES container uses `crypto.getRandomValues()` directly for its per-file salt and does not use this fallback.

**Recommendation:** Remove the fallback for security-sensitive randomness. Fail closed if a cryptographically secure random source is unavailable.

### Finding C – Plain-Text Saved Passwords

**Severity: Medium**

The application explicitly stores optional saved keys in browser storage in plain text.

Anyone with access to the same browser profile or its stored data may be able to retrieve them.

**Recommendation:** Keep the warning prominent. Consider an option to encrypt saved keys or disable persistent key storage entirely.

### Finding D – External JavaScript Dependency

**Severity: Medium**

The MP3 encoder (`lamejs`) is loaded dynamically from external CDNs.

A compromised dependency or delivery source could execute JavaScript inside the BrAiNVC page, potentially accessing application data, entered passwords and file contents.

This is particularly relevant because cryptographic operations and file processing happen in the same page context.

**Recommendation:**
- Prefer a locally bundled, version-pinned dependency.
- Use Subresource Integrity (SRI) where applicable.
- Consider a restrictive Content Security Policy.
- Keep external dependencies away from security-sensitive code paths.

### Finding E – Custom Cryptographic Integration

**Severity: High / Requires Independent Review**

Although AES-GCM and PBKDF2 are standard primitives, the surrounding implementation is custom.

This includes:
- Custom SHA-256 and HMAC implementation.
- Password-based key separation.
- Custom CBF keystream generation.
- Password-dependent announce and header protection.
- Custom container format and block handling.

Using established primitives does not automatically make their combination secure.

**Recommendation:** Add known-answer tests for SHA-256, HMAC and key derivation. Test AES-GCM container handling against corrupted, truncated, reordered and modified blocks. Obtain independent cryptographic review before making stronger security claims.

## 4. README Review

The README has several good security practices:

- It distinguishes scrambling from encryption.
- It explains that public CBF streams are not confidential.
- It documents the fixed PBKDF2 salt.
- It warns about offline password guessing.
- It explains that saved keys are stored in plain text.
- It recommends established encryption tools for sensitive files.
- It clearly labels the project as experimental.

A few statements should remain carefully qualified:

- "Every video looks different" describes the intended scrambling behavior, not a cryptographic security guarantee.
- "You cannot tell what is being sent" is too strong. Scrambling is not a substitute for encryption.
- "AES key is unique for every file" should be understood probabilistically, based on the random per-file salt.
- The README should continue to state clearly that the custom integration has not been independently audited.

**Documentation recommendation:** Keep the current experimental status and security warnings. Do not advertise BrAiNVC as a secure communication system.

## 5. Final Assessment

BrAiNVC v9+ has a meaningful improvement over a scrambling-only design:

**CBF provides the frame layer; AES-256-GCM provides the actual file confidentiality and authenticated encryption.**

This is a sound architectural direction. The custom CBF layer does not need to be cryptographically perfect for AES-GCM to protect the encrypted file contents, provided the AES implementation, key derivation, nonce handling and container processing are correct.

However, the fixed KDF salt, custom cryptographic integration, random-number fallback, plain-text saved keys and external JavaScript dependency remain relevant concerns.

### Conclusion

BrAiNVC v9+ should be described as an experimental data-transfer application with AES-256-GCM encryption, not as a professionally audited secure-transfer solution.

For highly confidential files, encrypt them independently with an established tool before transferring them through BrAiNVC.

---

**Review limitations:** This is a preliminary source inspection, not a penetration test, formal cryptographic analysis, independent code audit or security certification. No exhaustive adversarial testing was performed.
