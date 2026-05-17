# Top Notch Commercial Repairs

Website for **Top Notch Commercial Repairs Inc.** — Langley, BC.

A single-file modern marketing site for a commercial repair, maintenance, and in-store carpentry service company that works under one-year, multi-year, and on-call service contracts with retail chains, restaurants, department stores, grocery markets, and property managers across the Lower Mainland.

## Structure

```
.
├── index.html          # Self-contained site (HTML, CSS, JS inline)
└── assets/
    ├── logo-light.svg  # White logo for dark backgrounds (header/footer)
    └── logo-dark.svg   # Navy logo for light backgrounds
```

## Local preview

Open `index.html` in any modern browser:

```bash
open index.html
```

Or serve it with any static server:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploying

This is a static site — drop the folder on any host:

- **GitHub Pages**: Settings → Pages → Source: deploy from main branch / root
- **Netlify**: drag the folder onto netlify.com
- **Vercel**: `vercel deploy`
- **Any web host**: upload via FTP/SFTP

## Tech

- Plain HTML, CSS, and JavaScript — no build step
- Google Fonts (Inter, Fraunces)
- Unsplash CDN imagery
- Inline SVG logo and icons
