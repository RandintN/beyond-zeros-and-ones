# Beyond Zeros and Ones

An interactive slide presentation that explores why the future of computing could be ternary (radix‑3) rather than strictly binary. The presentation discusses radix economy, balanced ternary, and emerging multi‑valued logic trends across memory and communication.

- Live page: open `index.html` locally or host via any static server.
- License: see `LICENSE.txt`.

## Features
- Single‑page, responsive slideshow built with Tailwind CSS
- Keyboard navigation (Left/Right arrows)
- Lightweight, no build step required

## Getting Started
1. Clone or download this repository.
2. Open `index.html` in your browser.
   - Alternatively, serve the folder with any static server (e.g., `python -m http.server 8080`) and visit `http://localhost:8080/`.

## Project Structure
- `index.html` — The entire presentation UI and content.
- `robots.txt` — Crawler directives (currently allow all).
- `site.webmanifest` — PWA metadata (name, colors, display mode, etc.).
- `LICENSE.txt` — License file.

## Deployment
- GitHub Pages: push to a public repo and enable Pages (root folder).
- Any static host (Netlify, Vercel, Cloudflare Pages, S3/Static website hosting) will work out of the box.

## PWA / Manifest
A basic Web App Manifest is included at `site.webmanifest` with:
- name/short_name and description
- dark theme/background colors to match the page
- standalone display mode

Note: The manifest references an icon `icon.png`. If you intend to support add‑to‑home‑screen, place a 192×192 PNG at that path (and optionally provide larger sizes like 512×512 and maskable variants).

## SEO / Robots
`robots.txt` is configured to allow crawling of the entire site. If you later add private routes, update `robots.txt` accordingly.

## Contributing
Feel free to open issues or PRs to improve content, navigation, or accessibility.
