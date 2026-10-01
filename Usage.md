**English** | [简体中文](Usage.zh-CN)

# Usage

[Home](Home) · [Installation](Installation) · [FAQ](FAQ)

Open the app at https://nuoyax.github.io/qr-studio/ (or run `npm run dev` locally). The app has two tabs: **Generate** and **Decode**, plus a shared **History** panel.

## Generate

### Single QR

1. Open the **Generate** tab.
2. Enter text or a URL with live preview.

### Structured templates

Instead of raw text, use a form to build the payload. Supported templates:

| Template | Built from |
| --- | --- |
| URL | URL field |
| Wi-Fi | SSID / password fields |
| vCard (contact) | contact fields |
| SMS | number + message |
| Email | address + subject/body |
| Phone | phone number |
| Geolocation | latitude / longitude |

### Stylized QR

- Module shape: **square / rounded / dot**.
- Custom finder (eye) pattern color.
- **Centered logo embed** — error correction is auto-raised to **H** to compensate for the covered area.

### Options

- Size
- Error-correction level: **L / M / Q / H**
- Margin
- Foreground and background colors

### Batch generate

1. Paste multiple rows, or import from **XLSX / TXT / CSV**.
2. Generate all at once.

### Export

- Download each PNG individually.
- **Download all as a ZIP**.
- **Export the content list to XLSX**.
- **SVG export** for the single plain-text QR (vector, scalable).

## Decode

### Single image

Pick an image file and read the QR code inside.

### Paste image

Copy a screenshot or image, then press **Ctrl+V** anywhere on the Decode tab to decode it instantly.

### Camera scan

Scan a QR code live with your device camera. Front/back switching is available on multi-camera devices; it stops automatically on the first hit. Camera access requires HTTPS or `localhost` (browser security).

### Batch decode

Drag & drop or select multiple images at once; results are listed in a table.

### Export

- Copy any decoded value to the clipboard.
- **Export all results to XLSX** (file name, decoded text, status).

## General

### Language

Switch between English (default) and 简体中文; your choice is remembered.

### Dark mode

Auto-detects the OS preference on first visit; the toggle persists.

### History

Recent generated and decoded items are stored locally. You can restore, clear, or export them as **CSV / JSON**.

## Usage tips

- **Batch generate from Excel**: put one content entry per row (a column named `Content` / `Text` / `URL` is preferred, otherwise the first column is used). Import the `.xlsx` and click Generate.
- **Paste to decode**: take a screenshot (`Win+Shift+S` / `Cmd+Shift+4`), then `Ctrl+V` / `Cmd+V` on the Decode tab — the QR inside the image is read immediately.
- **Camera scan**: requires HTTPS or `localhost` (browser security). On phones, the back camera is preferred.
- **Error-correction level**: higher levels (Q/H) tolerate more damage but produce denser codes. `M` is a good default; a logo embed forces `H`.
