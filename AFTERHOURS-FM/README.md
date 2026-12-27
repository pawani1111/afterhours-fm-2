# AFTERHOURS FM

A Gen Z-inspired, dark cherry + chrome music discovery web app. The prototype recommends songs based on mood, genre, and an energy preference.

## Features
- Mood-based recommendations using cosine similarity
- Multi-genre catalog
- Genre filter and energy slider
- Save/remove favorites using browser localStorage
- Shareable mood card with copy-to-clipboard
- Responsive dark cherry + chrome UI
- External YouTube search links for listening

## Run locally
This is a static website. You do not need Python or packages to preview it.

1. Extract the ZIP file.
2. Open `index.html` in Chrome, Edge, or Firefox.

For local development, you can also serve it from the project folder:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Important notes
- This version uses a manually curated demo catalog with illustrative feature values. It is a working UI/logic prototype, not a validated music recommendation model trained on real audio features.
- The displayed percentage is a similarity score, not a probability that a listener will like a song.
- Favorites are stored in the current browser/device and are not synced across devices.
- Listening links open YouTube search results. This app does not host or stream copyrighted music.
- Before public release, replace or expand the demo catalog with metadata/features from a dataset whose license permits your intended use, and evaluate recommendation quality with user feedback.
- This static version has no server-side database or account system.

## Suggested next steps
1. Replace demo values with real, appropriately licensed dataset features.
2. Evaluate recommendation quality using user ratings.
3. Add a Python/scikit-learn backend if your course requires a Python-based ML implementation.
4. Deploy the static site on GitHub Pages, Netlify, or Vercel.
