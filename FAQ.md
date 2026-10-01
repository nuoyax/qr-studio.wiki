**English** | [简体中文](FAQ.zh-CN)

# FAQ

[Home](Home) · [Installation](Installation) · [Usage](Usage)

## Is it free?

Yes. QR Studio is released under the MIT license, and there are no accounts, paid tiers, or server-side services in the code.

## Does it need a server? Is my data uploaded?

No. The app is 100% client-side — all generation and decoding runs in your browser, and no data is uploaded to any server. Generated/decoded items are kept in your browser's `localStorage` (history is capped at 50 entries) and never leave your device.

## Which browsers are supported?

The project does not document an explicit browser-support matrix. The app is built with Vite 6 for a modern browser with JavaScript enabled (as stated in the app's structured metadata). Features that use platform APIs have extra requirements:

| Feature | Requirement |
| --- | --- |
| Camera scan | A browser exposing `getUserMedia` (camera), served over HTTPS or `localhost` |
| Paste-image decode | A browser supporting clipboard paste events |
| Dark mode / language / history | Browser storage (`localStorage`) available |

If a browser API is unavailable, the corresponding feature will not work; the rest of the app is unaffected.

## Does it work offline?

All processing happens locally in your browser, but the project ships no service worker or PWA manifest, so the hosted page itself is not cached for offline use — you need a connection the first time you load it. A locally built copy served from `localhost` or any static host works the same way.

## What is the license?

MIT. See `LICENSE` in the repository — copyright (c) 2026 halo.

## How do I report a bug or request a feature?

Open an issue on GitHub: https://github.com/nuoyax/qr-studio/issues

The repository does not include issue or pull-request templates, so please include the browser and version, the steps you took, and what you expected versus what happened.

## Where is the version history?

See `CHANGELOG.md` in the repository: https://github.com/nuoyax/qr-studio/blob/master/CHANGELOG.md

## Can I self-host it?

Yes. Run `npm run build` and serve the contents of `dist/` from any static host. See [Installation](Installation).
