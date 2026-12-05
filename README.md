# ConvertLab

> **Original pixels in, original files out.**  
> A 100% offline, zero-dependency, client-side batch image converter packed into a single `index.html` file. No servers, no uploads, and **0 bytes leave your device**.

---

## Highlights

- **100% Offline & Private** — All decoding, rendering, and encoding run locally in your browser tab using HTML5 Canvas and vanilla JavaScript.
- **Zero Dependencies** — Single-file architecture (`index.html`). No build tools, no npm packages, no backend.
- **Batch Processing** — Drop up to **50 files** at once (up to **50 MB** each).
- **Flexible Input** — Drag & drop files, browse from disk, or paste images directly from your clipboard with `Ctrl+V`.
- **Input / Output Lightbox** — Click any queued item to inspect and toggle between the original input and converted output.
- **Single or ZIP Export** — Download converted files individually or export the entire batch as a `.zip` archive (built in pure JS with CRC32).

---

## Supported Formats

| Direction | Formats |
| :--- | :--- |
| **Input** | `PNG`, `JPG` / `JPEG` (`JFIF`, `PJPEG`, `PJP`), `WEBP`, `AVIF`, `SVG`, `SVGZ`, `GIF`, `BMP`, `ICO` |
| **Output** | `PNG`, `JPG` / `JPEG`, `WEBP`, `AVIF`, `ICO` (multi-size 16–256px), `SVG` (embedded wrapper), `PDF` (one image per page) |

> **Note:** Encoding to `AVIF` depends on browser support. Lossy/opaque formats (`JPG`, `PDF`) flatten transparency onto white.

---

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/aizayano/convertlab.git
   cd convertlab
   ```
2. **Open `index.html`** in any modern browser (Chrome, Edge, Firefox, Safari) — no local server or build step required.

---

## How It Works

1. **Drop** your images into the tray (or paste with `Ctrl+V`).
2. **Pick** your target output format (`PNG`, `JPG`, `WEBP`, `AVIF`, `JPEG`, `ICO`, `SVG`, or `PDF`).
3. **Convert & Export** — download individual files or save the whole batch as a `.zip`.

---

## License

Licensed under the [MIT License](LICENSE).

---

## Author

**Aizayano**  
- GitHub: [@aizayano](https://github.com/aizayano)
- X: [aizayano](https://github.com/aizayano)
