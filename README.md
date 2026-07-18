# Ramen Bar → Jazz Reveal

A scroll-scrubbed video reveal: an unassuming alley shutter opens into
a yatai ramen stall, then a back door opens into a hidden jazz lounge.

## How it works
Two video clips are scrubbed frame-by-frame as the user scrolls,
using `video.currentTime = progress * video.duration` tied to scroll
position within a tall (`400vh`) sticky section.

## Files
- `index.html` — self-contained demo (videos embedded as base64, no
  external files needed)

## Local preview
Just open `index.html` in a browser, or serve the folder locally:
```
python3 -m http.server 8000
```
then visit `http://localhost:8000`.

## Deploy on GitHub Pages
1. Push this repo to GitHub.
2. Settings → Pages → Source: `main` branch, `/ (root)`.
3. Your demo will be live at `https://<username>.github.io/<repo>/`.
