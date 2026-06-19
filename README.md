<div align="center">

# Orenvo PDF

**Local-first PDF and image tools for Windows and macOS — free, forever.**

![Version](https://img.shields.io/badge/version-0.9.4-blue)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-lightgrey)
![Price](https://img.shields.io/badge/price-Free%20Forever-brightgreen)
![License](https://img.shields.io/badge/license-Proprietary-red)

[Download](#download) · [Features](#features) · [Installation](#installation)  · [Support](#support)

</div>

---

## About

Orenvo PDF is a lightweight desktop app for the document tasks that interrupt everyday work: merging PDFs, shrinking oversized files, building PDFs from images, and converting between image formats. It's built with **Tauri** and a native **Rust** backend, so processing happens entirely on your machine — nothing is uploaded, and no internet connection is required.

Every tool is completely free. No daily limits, no watermarks, no account, and no Pro tier — what you see is what you get.

## Features

| Tool | What it does |
|---|---|
| **PDF Merge** | Combine multiple PDFs into one, in the order you choose. |
| **PDF Compress** | Reduce file size with adjustable compression and a size estimate before export. |
| **Image to PDF** | Turn JPG, PNG, or WebP images into a single ordered PDF, with custom page sizes. |
| **Image Converter** | Batch-convert images between JPG, PNG, and WebP. |

Plus dark/light themes, accent colors, and a configurable default output folder.

## Download

Get the latest build from the [Releases page](https://github.com/kenolabs11-sys/orenvopdf/releases) — installers are available for **Windows** and **macOS**.

## Installation

Orenvo PDF isn't code-signed yet, so both operating systems will show a first-run security warning. This is expected for an independently distributed app — here's how to get past it.

<details>
<summary><strong>Windows — "Windows protected your PC"</strong></summary>

1. Run the downloaded installer.
2. When SmartScreen appears, click **More info**.
3. Click **Run anyway**.
4. Finish the installer and launch Orenvo PDF.

</details>

<details>
<summary><strong>macOS — "can't be opened because it is from an unidentified developer"</strong></summary>

1. Drag **Orenvo PDF** into your **Applications** folder.
2. Open **Terminal** (`Cmd + Space` → type `Terminal` → `Enter`).
3. Run:

   ```bash
   xattr -cr "/Applications/Orenvo PDF.app"
   open "/Applications/Orenvo PDF.app"
   ```

4. The app will open normally from then on.

</details>

## Support

Orenvo PDF is free with nothing to unlock. If it's useful to you, a coffee is appreciated: **[ko-fi.com/kenolabs](https://ko-fi.com/kenolabs)**

Questions or bug reports: [support@kenolabs.dev](mailto:support@kenolabs.dev) · [kenolabs.dev](https://kenolabs.dev)

## License

© KenoLabs. All rights reserved.


<img width="1242" height="851" alt="Image_to_pdf" src="https://github.com/user-attachments/assets/ab01eb75-d6c3-4204-9bff-bf79b02a1d8c" />
<img width="1245" height="858" alt="Dashboard" src="https://github.com/user-attachments/assets/7e50c505-1ee6-468a-b4eb-52dcfe53d21e" />
<img width="1252" height="850" alt="Compress_Pdf" src="https://github.com/user-attachments/assets/bd5b3b31-0932-4f1b-9036-990bb4cc2028" />
<img width="1238" height="845" alt="Basic_Image_Converter" src="https://github.com/user-attachments/assets/b7350914-7838-413d-849e-62ede840832e" />
<img width="1247" height="849" alt="Settings" src="https://github.com/user-attachments/assets/d7985aa7-efb0-4036-a650-73fd9bbca803" />
<img width="1255" height="850" alt="PDF_Merge" src="https://github.com/user-attachments/assets/2953c3bf-a498-4740-a131-4de9105c05fb" />
