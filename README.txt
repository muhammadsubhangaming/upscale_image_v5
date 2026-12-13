Bulk image upscaler
-------------------
Open index.html in any modern browser (Chrome, Edge, Firefox, Safari).
Works offline: libraries are included in the lib folder.

- Drop single images or ZIP files (JPG, PNG, WebP, BMP).
- Choose 2x / 3x / 4x or a target width.
- DPI (72/150/300/600) written into every JPEG; Print mode sizes by inches x DPI.
- Pure resampling (Lanczos3 / bicubic / nearest). No AI restoration, no sharpening.
- Save options: straight into a folder (Chrome/Edge), auto ZIP download,
  separate auto-downloaded JPEGs, or manual Download button.

To put it online, upload this whole folder to any static host
(Netlify Drop, GitHub Pages, Vercel, cPanel public_html, etc.).

Libraries: JSZip 3.10.1 (MIT/GPLv3), pica 9.0.1 (MIT).
