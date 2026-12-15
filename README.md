# SUBZERO VINYL

SUBZERO VINYL is a neon-inspired vinyl record shop website featuring a homepage, a browsable catalog, and artist spotlights.

## Pages

- **Home (`index.html`)** — introduces the store, highlights moods and featured records, and links to the catalog and artist pages.
- **Vinyl Catalog (`catalog.html`)** — displays 16 records with genre filters, album details, and native audio previews.
- **Artists (`artists.html`)** — presents 16 artist cards with short biographies and animated cards that reveal each artist's top five songs.

## Features

- Built with HTML and CSS; no JavaScript is used.
- CSS-only genre filters, artist-card flips, and a manually controlled featured-record carousel.
- Responsive layouts styled with custom CSS and Bootstrap 5.3.3.
- A custom vinyl-record icon in the browser tab.
- Local album artwork and MP3 preview files are stored in `assets/`.
- Google Fonts and Bootstrap CSS are loaded from CDNs, so an internet connection is needed for those external styles and fonts.

## Getting Started

1. Open the project folder in VS Code.
2. Open `index.html` in a browser. For best results with local audio previews, serve the folder using a local web server such as the VS Code Live Server extension.
3. Use the site navigation to browse the catalog or artist spotlights.

## Project Structure

```text
Projet/
├── index.html
├── catalog.html
├── artists.html
├── css/
│   └── style.css
└── assets/
    ├── artist images
    ├── audio previews
    └── vinyl.svg
```

Keep the asset filenames and their references in the HTML in sync when replacing images or audio files.
