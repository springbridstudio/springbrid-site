# Springbrid — The Offer Page

A single-page premium offer site for Springbrid, Africa's premier CGI visualization studio.

## Structure

```
springbrid-site/
├── index.html       # The entire website (HTML + CSS + JS in one file)
├── frames/          # 77 hero video frames for scroll-scrub effect
│   ├── frame_0001.jpg
│   ├── frame_0002.jpg
│   └── ... (77 total, ~15MB)
└── README.md        # This file
```

## How it works

The site is a single HTML file with embedded CSS and JavaScript — no build step, no framework, no dependencies beyond what loads from CDNs at runtime.

**External resources loaded at runtime:**
- Google Fonts (Fraunces + Inter Tight)
- Unsplash images (portfolio thumbnails, service previews)

**Local assets:**
- `/frames/` — 77 JPG frames for the hero scroll-scrub animation (derived from HERO1.mp4)

## Hero scroll-scrub

The hero uses an Apple-style pinned scroll with frame-by-frame playback:
- Hero wrapper is 300vh tall (3 screen heights)
- Hero section is `position: sticky` inside it
- As the user scrolls the 300vh range, the canvas paints frames 1 → 77
- All 77 frames preload at page load with a progress indicator

## Hosting

This site is a static site — no server required. Drop the whole folder onto:
- Netlify Drop: https://app.netlify.com/drop
- Vercel: https://vercel.com
- Cloudflare Pages: https://pages.cloudflare.com
- Any static host (S3, GitHub Pages, etc.)

## Replacing placeholder imagery before launch

All portfolio images, service previews, and the stats background currently use Unsplash URLs as placeholders. Search the HTML for `images.unsplash.com` to find every location and swap in Springbrid project renders.

To replace the hero video, re-extract frames from a new source and overwrite `/frames/` — keep the same file naming (`frame_0001.jpg` through `frame_0077.jpg`).

## Browser support

Tested on modern Chrome, Safari, Firefox, Edge. Uses:
- CSS Grid, Flexbox, `clamp()`, CSS variables
- `position: sticky`
- `IntersectionObserver`, `requestAnimationFrame`
- Canvas 2D
- `devicePixelRatio` handling

Respects `prefers-reduced-motion`.
