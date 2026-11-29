# BrAiNVC `v6.4`

**Optical + acoustic data link** – turn any file into a stream of pixel frames (or sound), show it on a screen, put it into a video or an audio file, and read it back from a screen, a video file, a camera or an audio file.

[![Web v6.4](https://img.shields.io/badge/▶_Web_v6.4-4cd98a?style=for-the-badge)](https://braineebug.github.io/brainvc/brainvc.html)
[![Status](https://img.shields.io/badge/status-experimental-ffb454?style=for-the-badge)](#-Components)
[![Use](https://img.shields.io/badge/use-private_%2F_non--commercial-lightgrey?style=for-the-badge)](#️-disclaimer--usage-restrictions)


> [!IMPORTANT]
> **Please use the web version v6.4.** Older  (v4.0, v2) are kept in the `old/` folder to read old videos (see [Versions](#-Components)).
> BrAiNVC is **not safe** and still in **test mode** – please follow the [restrictions](#️-disclaimer--usage-restrictions) below. Really.

---

## ✨ What it does
[`PROJECT-VIDEO 6.2`](https://www.youtube.com/watch?v=WrPOs6CWowY) [`TEST-VIDEO 6.2 RAW`](https://www.youtube.com/watch?v=RLE1k7EdpJI)
- **Encode** a file into pixel frames (header, CRC16, Reed-Solomon error correction)
- **Show** the frames on a screen or **export** them as a video file
- **Scan** them back live from a screen, a video file or a camera
- **A-Link** – the same frames as sound: create **WAV, MP3 or WebM/Opus** files and read them back
- **A-Link live input** – listen through a **microphone** (webcam mics included) or the **audio of a shared screen / tab** and decode while it arrives: level, spectrum, raw frame bytes (hex), frame counters and clock tracking. No sound is played back
- **Small videos** – the Auto bitrate adapts to the data rate, so video files stay small
- **Big files** – 32-bit frame counters, no more 65 535-frame limit
- **Auto-detect (RX/TX Format)** – the sender shows a small *announce frame* before every pass (grid, K, M, file size, data rate, **file name and type** and a **SHA-256 checksum**). The receiver reads it and sets its Format by itself, so nothing has to be typed in. Old videos still work, and old receivers just ignore the extra frame. Your own Profile / Grid / K / M values are **not** overwritten by this – the receiver shows what it currently uses ("Receiver uses": 🌚 = taken from the sender, 🌑 = your own values), and your values stay in use for sending, A-Link and the Test Lab. With **RX/TX Format off** nothing is announced at all
- **File name + verification** – the announced file name (with extension) is shown while receiving and used for the download. When the file is complete, its SHA-256 is compared with the announced one: *SHA-256 matches* or a red *does NOT match* warning. Names from the air are sanitised (no paths or special characters); names longer than 27 bytes are shortened, the extension stays
- **Format profiles** – ready-made Grid / K / M presets (*VideoHS / MaxK*, *AudioHS / MaxK*) as a starting point; change the values afterwards and the profile switches to *Custom / manual*, which remembers your own values. The selected profile is remembered
- **Test Lab** – repeatable **Transport Tests** (Optic loopback and A-Link modem, optionally through a real video or audio codec) with 1 / 10 / 100 MB test data, several runs, a bit-exact integrity check and CSV / JSON export, plus **Input Tests** for a real microphone or tab-audio input. The Transport Tests need no camera, microphone or second device
- **Simple navigation** – a header switch picks **Optical**, **Audio** (A-Link) or the **Lab** (Test Lab); **Receive** and **Send** sit in the Format bar, which is the same on every page. Works well on a phone too
- **Collapsible boxes** – every box can be folded away, and BrAiNVC remembers which ones are open
- **Fast** – the data rate can be as high as the video frame rate, e.g. a 30 fps video carrying 30 data frames per second
- **Your own layout** – the **🪛** button in the header (Layout mode) lets you drag and resize every box and saves the arrangement in your browser


## 🚀 Quick start

1. Open **[BrAiNVC](https://braineebug.github.io/brainvc/brainvc.html)** in your browser.
2. Header switch **Optical**, then **Send** in the Format bar: pick a file and choose **Video file** or **Screen**. Changing Grid, K, M or the speed updates the chosen file right away. With Screen, the beacon (logo, then 3-2-1) runs first, so you have time to start the receiver and align it.
3. **Receive** in the Format bar: choose screen, video file or camera as source and let it decode. The format is taken from the sender automatically (the **RX/TX Format** switch in the Format box); you can switch that off and set Grid, K and M by hand. Then the sender does not announce its format either, so both sides need the same values.
4. Header switch **Audio** (A-Link, optional): on **Send** pick a file and press *Create audio* (default profile: WAV, lossless), or choose another profile and format first. On **Receive** load the audio file, or listen live with *Live input*.
5. **Test Lab** (optional, the **Lab** button in the header): choose transport, codec, file size and number of runs, then press *Run benchmark* to check that your settings transfer the data bit-exactly. To test a real microphone or tab-audio input use *Input Tests*.


## 🔊 A-Link (acoustic data link)

A-Link uses the same frames, CRC16 and Reed-Solomon recovery as the optical link, but sends them as 2-FSK or 4-FSK tones.

- **Formats:** WAV (lossless), MP3 and WebM/Opus, for creating and for reading. MP3 encoding loads the *lamejs* library from a CDN once, so it needs an internet connection the first time.
- **Self-describing:** a fixed 1200 baud preamble (sync word plus all settings, file name and SHA-256 checksum) leads into the data, so the receiver finds the start and the settings on its own, even when a codec delays the signal. You only set values on the sending side.
- **File name and checksum:** the header always carries the SHA-256 checksum, so every finished file (offline or live) is verified. The **RX/TX Format** switch in the Format box decides whether the file name and type are sent too; with it off only the checksum is sent and the download is named *brainvc-restored.\<ext\>*. A-Link files made with versions before v6.4 have a different header and cannot be read – create them again.
- **Settings:** (the *Settings* box) baud, lowest tone, tone spacing, 2 or 4 tones, level, sample rate, codec bitrate and profiles. Frame size, K and M come from the shared **Format** panel.
- **Verify after creating:** finished MP3 and WebM files are decoded again at once, so you see immediately whether the settings survive the codec.
- **Live input:** pick *Microphone / line in* or *Screen or tab audio* (tick "Share tab audio" in the browser dialog) and press *Start listening*. Start the receiver before the sender, because the preamble at the beginning is needed. Echo cancellation, noise suppression and auto gain are switched off. You see level, spectrum with the tone positions, the link settings read from the header, good / bad frames, Reed-Solomon progress, the tracked clock offset between the two devices and the raw bytes of the last frames. *Keep recording* lets you save the capture as WAV. Over the air use low rates (about 600–1200 baud, 2 tones).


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

Press the **🪛** button in the header, then drag a box to move it or drag its corner to resize it. **Undo changes** takes back everything you moved since you pressed 🪛, **Done** leaves the edit mode. The full **Reset layout** (back to the default arrangement) is on the About page. This works in all tabs, including the Test Lab. Boxes can also be folded with their title bar (open / closed is remembered per box). Each tab keeps its own arrangement, so boxes no longer jump around when the video window or a status text changes size.


## 🧩 Components

| Part | Purpose |
|---|---|
| `brainvc.html` | Web edition v6.4 – live scanner, encoder, video export, A-Link audio (files and live input), Test Lab. |
| `old/` | Older : **v4.0** (16-bit frame counter) and **v2** (including the runtime live-scanner you can try out) |

---

## ⚠️ Disclaimer & Usage Restrictions

**BrAiNVC is intended strictly for private, personal and non-commercial use.**

Use by companies, commercial organizations, military organizations, government agencies, public authorities or other institutional entities is **not permitted without prior explicit written permission from the project author.**
Such organizations must contact the author and obtain approval before using, deploying, integrating or distributing BrAiNVC.

### 🔒 Security Notice

BrAiNVC is an experimental project, provided **AS IS**, without any guarantee of security, reliability, availability or data integrity.
It has not been designed, audited or certified for professional, commercial, military, governmental or security-critical environments.

- No guarantee of confidentiality or secure data transmission.
- No protection against interception, manipulation or unauthorized access.
- Must **not** be used to transmit sensitive, confidential, classified or otherwise critical information.
- Must **not** be considered a secure communication system.

### 📄 No Warranty / Limitation of Liability

The software is provided without any express or implied warranty. The author accepts no responsibility for damages, data loss, security incidents or other consequences resulting from use or misuse of this project, to the extent permitted by applicable law.

**By using BrAiNVC, you acknowledge and accept these limitations and usage restrictions.**

If you represent a company, military organization, government agency or other institution and wish to use BrAiNVC, please contact the project author for prior authorization.
