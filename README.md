# Kalysta Express 🚂

An ambient night-train web page that streams **live local radio** from wherever you are.
Board a make-believe Indian sleeper train, watch the countryside and stations roll past a
rainy window, toggle rain / fan / thunder, and tune into real FM & internet stations near you.

🔗 Live at **[kalysta.in](https://kalysta.in)**

## Features
- **Live radio** — auto-detects your region (by IP, no prompt) and plays the nearest/most-popular
  stations, pulled live from the community directory [radio-browser.info](https://www.radio-browser.info).
  Optional precise location, country picker, search box, and a "Popular" quick-pick row.
- **Hand-made ambience** — rain, ceiling fan, distant thunder with lightning, train horn, and a few
  generated tunes, all synthesised live in the browser (no audio files).
- **A living window** — the night countryside, passing stations, chai stall, coolie, stray dog and
  passengers are all drawn frame by frame on a canvas.
- **Your ticket** — kilometres travelled and chai sipped are saved in your browser; copy a branded
  ticket image to share.

Everything runs client-side in a single `index.html` — no build step, no backend.

## Hosting
Static site. Files that must be deployed together:

| File | Purpose |
|------|---------|
| `index.html` | the whole site |
| `og.png` | social-share preview image |
| `CNAME` | custom domain (`kalysta.in`) for GitHub Pages |

HTTPS is required (the player only requests HTTPS streams). GitHub Pages provides it automatically.

## Credits
Designed with chai & code by **Anik**.
Station data and audio streams belong to their broadcasters, via radio-browser.info.
