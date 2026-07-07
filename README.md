# Carousel → PDF

Turn 6 carousel panel images into a LinkedIn-ready PDF document. Runs 100% in the browser — no uploads, no server.

**Live:** deployed on Vercel as a static site.

## How it works
- Drop JPG/PNG/WebP panels (they sort by filename)
- Drag to reorder
- Download a PDF sized to your panel dimensions (e.g. 1024×1280 → exact 4:5 pages)

## Stack
- Single static `index.html`
- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT) via cdnjs for PDF generation
- Canvas API for image normalization (WebP → JPEG, alpha flattened)
