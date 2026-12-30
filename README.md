# DX Live Panel by YO2CR

**Cluster and DXpeditions in real time** (formerly "Shack Panel").

A stand-alone WiFi shack display for the **Waveshare ESP32-S3-Touch-LCD-7** (800x480) and
**ESP32-S3-Touch-LCD-7B** (1024x600, the picture sits in the middle with a black border):
UTC and local clock, weather with a 7-day forecast, band conditions, DX cluster spots
(up to 3 clusters) marking the countries you still need, active and upcoming DXpeditions,
alerts, night mode, English / Romanian.

Needed and unconfirmed countries come from your logbooks: **QRZ.com, ARRL LoTW, Club Log, eQSL**
(red = never worked, orange = worked but not confirmed, purple = needed on that band).
The "Heard near me" filter shows only spots reported within 500 / 1000 km of you.
A station you already worked on the spot's band and mode (CW / phone / digital) gets a red arrow and
WORKED after the country (or is hidden), and the DXpeditions page shows the band-mode slots you already have.
Optional **phone notifications** (free ntfy app, no account) for a NEW ONE, wherever you are.

With the optional PC agent (Windows): your radio's frequency on the panel and
"tap a spot -> the radio goes there" (Yaesu, Icom, Kenwood, Elecraft, Xiegu ... via Hamlib).

<img width="800" alt="The panel in the shack" src="https://github.com/user-attachments/assets/2085a316-2238-48b0-b6b1-eed3253b369c" />

<img width="800" alt="Main screen with a NEW ONE alert" src="https://github.com/user-attachments/assets/c9828518-f593-4b6c-9c06-19a539453a89" />

<img width="400" alt="Setup page" src="https://github.com/user-attachments/assets/1cc7356f-143e-4f7f-a98a-25b59a69c3c7" /> <img width="400" alt="Spots and alerts page" src="https://github.com/user-attachments/assets/c93355e4-b06f-4c08-92e9-13681fdf913a" />

## Download

Go to **[Releases](../../releases/latest)** and download `Shack_Panel_YO2CR_kit_EN_....zip`.
Inside: `GUIDE_EN.txt` (step by step setup), the panel firmware (800x480 board) and the PC agent.

For the **7B** board take `firmware_7b.factory.bin` (first install, by USB) or `firmware_7b.bin` (update) from the same page.
The manuals (PDF, English and Romanian) are there too.

## Updates

The panel checks this page once a day. When a new version is out it tells you on the screen:
SETUP > tap the version line at the top > **Update now**. Your settings are kept.

From v2026.12.31 the same tap also updates the PC agent. If you installed the agent before that version,
download the new kit once, run `PC\install_pc.bat` and restart Windows.

## Say hello

If you build one, please press **Star** at the top of this page or leave a note under **Issues**
(your callsign and country) - it is the only way I know who uses it.

If you like the panel and want to help: buy me a coffee at [ko-fi.com/yo2cr](https://ko-fi.com/yo2cr) ☕
(the panel also shows a QR code for it at start-up and in SETUP > Manual > About).

## Licence

Free for every radio amateur, for his own station. Not allowed: selling it, modifying it,
or publishing it elsewhere (link to this page instead). Provided as is, without warranty.
Copyright (c) 2026 YO2CR. Third-party components keep their own licences (see the kit).

73 de YO2CR
