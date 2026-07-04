# Position Check 📸

A just-for-fun web app: take a selfie (or upload a photo), watch the totally-scientific
scanner do its thing, and get told your position on the 0–1.5 scale:

| Score | Result |
|-------|--------|
| 0     | You are 0 — A Bottom! |
| 0.3   | You are 0.3 — A Vers-Bottom! |
| 0.5   | You are 0.5 — A Vers! |
| 1     | You are 1 — A Top! |
| 1.5   | You are 1.5 — A Vers-Top! |

## How it works

It doesn't. 😄 The result is **completely random** — no image analysis is performed
and the photo **never leaves the device** (there's no backend at all). The camera
feed and snapshot live only in the browser tab.

## Running it

It's a single static `index.html` — serve it over HTTPS (or `localhost`) so the
browser allows camera access:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or host it on GitHub Pages / Netlify / any static host.

## Features

- Front-camera selfie capture via `getUserMedia` (mirrored preview)
- Photo upload fallback when no camera is available
- Fake "analyzing" scan animation with rotating status messages
- Animated result meter from Bottom → Vers → Top
- For entertainment only 🏳️‍🌈
