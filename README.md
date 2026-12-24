# Museum of Arts & Heritage

A one-page museum website. It's plain HTML, CSS and JavaScript, with no build step.

## What's on the page

- **Hero banner:** a full-screen Nativity stained-glass window with a WebGL light effect. Coloured light beams stream out of the glass and follow the cursor on desktop. On touch devices the light drifts on its own.
- **Sticky menu bar:** see-through over the banner, solid black once you scroll past it, and a full-screen ☰ menu on tablets and phones.
- **Sections:**
  - What's New
  - Featured Masterpiece
  - Explore the Collections
  - A Symphony of Art
  - Visit (admission, hours and location)
  - Footer
- **Smooth scrolling:** uses [Lenis](https://github.com/darkroomengineering/lenis), loaded from a CDN, and switches off when the visitor prefers reduced motion.

## Run it locally

The WebGL effect needs the page to be served over HTTP, not opened as a file:

```
python -m http.server 8765
```

Then open http://localhost:8765.

## Files

- `index.html`: the whole page (styles and scripts included)
- `stained-glass.jpg`, `images/`: photos
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: browser tab and home-screen icons
- `images/og-image.jpg`: the preview image shown when the link is shared
- `fonts/Amstelvar-Roman.ttf`: the Amstelvar typeface (SIL Open Font License)
