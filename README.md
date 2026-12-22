# Troupe

Troupe reads your books aloud with a narrator and a different voice for each character. This repository holds its showcase page, which describes what the app does and shows screenshots and a short screen recording. The app's source code is private.

The page is plain HTML and CSS, with no scripts, no build step and nothing loaded from other sites.

## Files

- `index.html`: the page.
- `style.css`: dark only, with square corners, and lines only over the features. The speaker colours match the app’s dark theme.
- `favicon.svg`: the icon.
- `fonts/`: Archivo for the page and Literata for the quoted book text (SIL Open Font License, licence files beside them), Latin only.
- `images/`: screenshots from the app, all of public-domain books.
- `media/demo.mp4`: the screen recording, in H.264 video with AAC sound. GitHub rejects files over 100 MB.

## Preview

```sh
py -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from disk can block the stylesheet, because the page's security policy allows files from its own site only.

## Rules for changes

- No scripts, analytics, trackers, or fonts or anything else from other sites.
- Claim only what the app does. Check the app's README first, and leave out anything that has run only on an emulator or simulator.
- Book text, screenshots and the recording come from public-domain books only.
