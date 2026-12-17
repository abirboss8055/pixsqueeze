# PixSqueeze

A zero-upload, 100% client-side bulk WebP converter and image compressor built to cut file sizes without sacrificing visual sharpness. All image processing runs locally in the browser using the native Canvas API.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-UI-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Privacy](https://img.shields.io/badge/Processing-100%25_Local-10B981?style=flat-square)

**Live Application:** [https://heyabir.bro.bd/pixsqueeze/](https://heyabir.bro.bd/pixsqueeze/)

---

## Overview

Optimizing product photos and web assets usually means uploading private files to ad-heavy third-party servers or dealing with blurry over-compression. **PixSqueeze** handles bulk WebP, JPEG, and PNG conversion directly on your device—preserving alpha transparency, sharp edges, and original detail with zero server uploads.

## Key Features

* **Visually Lossless Presets:** Defaults to 90% quality with quick presets for **Ultra (95%)**, **Visually Lossless (90%)**, **Balanced (82%)**, and **Compact (72%)**, plus a live quality slider.
* **Progressive Sharp Downscaling:** Optional max-width resizing scales large images down in progressive half-steps with high-quality smoothing to prevent soft or blurry edges.
* **Smart Size Guard:** Detects when a lossy conversion exceeds the original file size on pre-optimized images and gently steps down quality to prevent file bloat.
* **Before/After Split Inspector:** Interactive side-by-side slider modal to inspect visual quality and exact byte savings before downloading.
* **Bulk Queue & ZIP Export:** Drag-and-drop multiple files, browse, or paste directly from clipboard (`Ctrl+V`), then download individual images or package the entire batch into a single `.zip` archive locally.
* **100% Private:** Zero backend, zero uploads, and zero tracking.

Usage
Open https://heyabir.bro.bd/pixsqueeze/.

Drop PNG, JPG, WebP, BMP, or AVIF files into the drop zone (or press Ctrl+V to paste).

Adjust the Compression Quality, Output Format, or Max Width as needed.

Click Inspect on any image to compare the original and compressed versions side by side.

Click Download for individual files or Download All (.zip) for the full batch.

## Repository Structure

```text
pixsqueeze/
├── index.html      # Complete single-file application (Tailwind CSS + Vanilla JS + JSZip)
└── README.md       # Project documentation