# Mirror Zone — Static Site Setup

This package is a static website: HTML, CSS, and images only. No Python, Node.js, or build step is required.

## Files included


| Path             | Purpose                                                                 |
| ---------------- | ----------------------------------------------------------------------- |
| `index.html`     | Page content, scripts, Arabic/English copy, contact form                |
| `css/styles.css` | Compiled styles (edit directly; do not rebuild from source)             |
| `imgs/`          | Site images: `logo.svg`, `header_image.jpeg`, `Vector-2.png`, `new.png` |


When zipping for handoff, include only these paths and this guide. Do not include `.git`, `MirrorZone/`, or `node_modules/`.

## Going live

1. Upload `index.html`, `css/`, and `imgs/` together, keeping the same folder layout.
2. Use any static host (Netlify, Vercel, GitHub Pages, S3, shared hosting, etc.).
3. Point your domain at the host and enable HTTPS there.
4. If the live site is not `https://mirrorzone.com/`, update production URLs in `index.html` (canonical link, Open Graph/Twitter tags, and JSON-LD blocks near the top of the file).

## What you need to know

**No build pipeline** — `css/styles.css` is already built. Content and styling changes are direct file edits.

**Contact form (EmailJS)** — Submissions are sent from the browser via EmailJS. You need access to the EmailJS account for the configured public key, service ID (`service_r5l2r8s`), and template ID (`template_vlpg2f5`), or re-point the form to your own EmailJS project in `index.html`. Keep form field `name` values aligned with the EmailJS template.

**Analytics** — Google Analytics measurement ID `G-WZJHTZ13FB` is in `index.html`. Replace it with your own ID, or remove the gtag block.

**Language and theme** — Arabic and English strings are in the `translations` object in `index.html`. Language and light/dark mode are saved in the browser (`site-lang`, `theme-mode` in `localStorage`).

**Common edits** — Copy: elements with `data-key` and the `translations` object. Images: files under `imgs/` (keep filenames or update `src` paths). Footer links: social, WhatsApp, phone, and email in the footer section of `index.html`.

**Not included** — The Django app on the `django` branch is a separate server-based version and is not part of this package.

## Quick check after setup

1. Load the homepage; switch EN/AR and light/dark; confirm images and layout.
2. Submit the contact form once and confirm delivery in EmailJS or the connected inbox.

