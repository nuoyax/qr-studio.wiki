**English** | [简体中文](Home.zh-CN)

# QR Studio

QR Studio is a browser-based QR code **generator and decoder** — it supports batch generation, paste-image decoding, camera live scanning, and XLSX import/export. Everything runs 100% client-side: no data is uploaded to any server. Built with React + TypeScript + Vite.

## Pages

| Page | Contents |
| --- | --- |
| [Installation](Installation) | Prerequisites, install/build commands, dev server, build output, deploy and release |
| [Usage](Usage) | Generate workflows (templates, styling, batch), decode workflows, history, tips |
| [FAQ](FAQ) | Free? Server? Browser support? Offline? License? Bug reports? |

## Key capabilities

### Generate
- Single QR — encode any text or URL with live preview.
- Structured templates — URL, Wi-Fi, vCard (contact), SMS, email, phone, and geolocation, built from form fields instead of raw text.
- Stylized QR — square / rounded / dot module shapes, custom finder (eye) colors, and centered logo embedding (error correction is auto-raised to H to compensate).
- Batch generate — paste multiple rows, or import from XLSX / TXT / CSV, and generate all at once.
- Customizable size, error-correction level (L/M/Q/H), margin, foreground and background colors.
- Export each PNG individually, download all as a ZIP, or export the content list to XLSX.
- SVG export for the single plain-text QR (vector, scalable).

### Decode
- Single image — pick an image file and read the QR code inside.
- Paste image — copy a screenshot or image and press Ctrl+V anywhere on the Decode tab.
- Camera scan — scan live with the device camera (front/back switching on multi-camera devices); stops automatically on first hit.
- Batch decode — drag & drop or select multiple images at once; results are listed in a table.
- Export — copy any decoded value to the clipboard, or export all results to XLSX (file name, decoded text, status).

### General
- 100% client-side — all processing runs in the browser; no data is uploaded to any server.
- Bilingual UI — English (default) and 简体中文, with the choice remembered.
- Dark mode — auto-detects OS preference on first visit; the toggle persists.
- History — recent generated and decoded items are stored locally; restore, clear, or export as CSV / JSON.
- Responsive layout for desktop and mobile.

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | React 18 |
| Language | TypeScript 5 |
| Build tool | Vite 6 |
| QR generate | `qrcode` |
| QR decode | `jsqr` |
| Spreadsheet | `xlsx` (SheetJS) |
| ZIP archive | `jszip` |

## Screenshots

| | |
| :--: | :--: |
| **Generate — single (light)**<br>![Generate single](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-single.png) | **Generate — dark mode**<br>![Generate dark](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-dark.png) |
| **Wi-Fi template**<br>![Wi-Fi](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-wifi.png) | **Batch generate**<br>![Batch](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-batch.png) |
| **Decode**<br>![Decode](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/decode.png) | **Chinese UI**<br>![Chinese](https://raw.githubusercontent.com/nuoyax/qr-studio/master/docs/screenshots/generate-zh.png) |

## Links

- Repository: https://github.com/nuoyax/qr-studio
- Live app: https://nuoyax.github.io/qr-studio/
- Changelog: https://github.com/nuoyax/qr-studio/blob/master/CHANGELOG.md

## License

MIT — see https://github.com/nuoyax/qr-studio/blob/master/LICENSE
