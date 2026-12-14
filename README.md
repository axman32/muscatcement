# Muscat Cement Products website

Single-page website for Muscat Cement Products (Muscat, Oman). Plain HTML, CSS and JavaScript, so there is no build step.

## Files
- `index.html` the whole page, including product details (blocks starting with `<template id="tpl-...">`)
- `assets/style.css` colours, layout and animation
- `assets/script.js` behaviour, plus the contact settings at the top of the file
- `assets/logo-mark.png`, `assets/favicon.png`, `assets/contours.svg` brand and background images

## Before launch
In `assets/script.js` (top of the file) replace the placeholder phone, WhatsApp, email and address.
Product specifications marked "To be confirmed" and the "Photo to come" tiles still need real content.

## Hosting (Cloudflare Pages)
Connect this repository in Cloudflare Pages. Build command: none. Output directory: `/`.

## Photos
Product photos are linked from Pexels (free to use) and Wikimedia Commons (kerbstones: Oto Zapletal, CC0). They are stock images shown for illustration; replace them with the company's own photos when available by changing the image addresses in `index.html`.
