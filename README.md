# StickerSit — Browser-Local Sticker Maker Toolkit

Live web app: **[https://stickersit.com/](https://stickersit.com/)** (100% browser-local processing, no sign-up, no watermarks).

## Core Tools

- **[Photo to Sticker Maker](https://stickersit.com/)** — Batch cut out 1–16 photos using local WebGL/WASM AI segmentation (`deeplab_v3`), refine edges with an interactive Erase/Restore brush, and add 24-angle die-cut outlines.
- **[PNG to Sticker Converter](https://stickersit.com/png-to-sticker)** — Add crisp white or colored die-cut borders (`0–32 px`) and drop shadows to transparent PNG artwork.
- **[Discord 320×320 APNG Sticker Maker (<512 KB)](https://stickersit.com/discord-sticker-maker)** — Resize GIFs, MP4/WebM clips, and PNGs to exact `320×320 px` and auto-quantize animated APNGs strictly under Discord's `512 KB` upload limit, with a `160px` dark-mode chat preview.
- **[Video to Animated WebP Sticker Converter (<500 KB)](https://stickersit.com/video-to-sticker)** — Convert short MP4/MOV/GIF clips into compliant `512×512` RIFF Animated WebP stickers for WhatsApp (powered by [`webp-apng-sticker-muxer`](https://github.com/bruce-hmz/webp-apng-sticker-muxer)).
- **[WhatsApp Sticker Pack Maker](https://stickersit.com/whatsapp-sticker-maker)** — Batch export `512×512` `<100 KB` transparent WebP stickers plus a `96×96` tray icon ZIP.
- **[Printable 300 DPI Sticker Sheet Maker (Cricut)](https://stickersit.com/photo-to-sticker)** — Tile shadow-free `2025×2775 px` (`6.75 × 9.25 in` at exact 300 DPI) transparent PNG sheets for Cricut Print Then Cut.
