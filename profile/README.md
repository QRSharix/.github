# QRSharix

Air-gapped transfer by animated QR codes with fountain codes: no network, no
account, no server. One device shows a stream of QR codes, the other films
them and rebuilds the file or the text, even when frames are missed.

**Open the app: https://qrsharix.github.io/** — it runs in your browser,
installs as a Progressive Web App and works offline.

| Repository | What it is |
|---|---|
| [qrsharix.github.io](https://github.com/QRSharix/qrsharix.github.io) | QRSharix, the web app (TypeScript) |
| [core](https://github.com/QRSharix/core) | QRSharix's core in Rust: frame protocol v3, LT fountain code, a sender for terminals and consoles |
| [specification](https://github.com/QRSharix/specification) | Requirements of the core and the shared protocol |

The Rust core speaks the app's frame protocol: its LT symbols are identical to
the app's, and the app receives what it sends.

Licence: BSD-3-Clause. Author: [Sébastien Celles](https://github.com/s-celles).
