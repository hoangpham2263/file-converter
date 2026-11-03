# File Converter

Convert files **right in your browser**. Nothing is uploaded to any server. File types are detected automatically; just pick what to convert to.

**Demo:** https://hoangpham.is-a.dev/file-converter/


## Features

- Drag and drop, file picker or **paste (Ctrl/Cmd + V)**, with many files at once
- **Automatic detection** of JPG, PNG, WEBP, AVIF, GIF, BMP and SVG images and PDFs
- **Image ↔ image:** convert to WebP, JPG or PNG (and AVIF if the browser supports it)
- **Image → PDF:** merge several images (and PDF files) into one A4 PDF, reordering with ↑ ↓
- **PDF → image:** each page becomes one image
- Five quality levels: Smallest, Small, **Default**, Sharp, Sharpest
- Download files one by one or **all as a ZIP**
- **Vietnamese / English** interface that follows light or dark mode

## How it works

- Images are drawn onto a `<canvas>`, then exported with `canvas.toBlob()`.
- PDF pages are rendered as images with [PDF.js](https://mozilla.github.io/pdf.js/).
- PDFs are merged with [pdf-lib](https://pdf-lib.js.org/): images fit an A4 page (landscape images get a landscape page), and existing PDF pages are copied as they are.
- ZIP files are created by a custom `zip.js`. No build step: just HTML, CSS and JavaScript.

> Note: animated GIFs keep only the first frame. JPG and PDF have no transparent background, so they use white.

## Run locally

```bash
git clone https://github.com/hoangpham2263/file-converter.git
cd file-converter
python3 -m http.server 8000
```

Open http://localhost:8000

## License

MIT © Phạm Quốc Hoàng
