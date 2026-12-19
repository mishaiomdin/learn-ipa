# IPA Master

A no-build, static Progressive Web App for IPA and introductory phonology practice. It is designed to be free to host and usable offline after the first successful load.

## Run locally

Service workers require HTTPS or localhost. In this directory run:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser. For iPhone installation, deploy the folder to a static HTTPS host (GitHub Pages is free), open the HTTPS URL in Safari, tap Share, then Add to Home Screen.

## GitHub Pages deployment

1. Create a public GitHub repository, e.g. `ipa-master`.
2. Upload all files in this folder to the repository root.
3. In Settings → Pages, select Deploy from a branch, `main`, `/ (root)`.
4. Open the published HTTPS URL in Safari on the iPhone.
5. Visit once while online, then Share → Add to Home Screen.

## Offline and fonts

The app shell, built-in exercises, chart and progress are cached locally. The font stylesheet requests Noto Sans, Noto Serif and New Computer Modern from Google Fonts; if those fonts have not been downloaded/cached by the browser, offline use falls back to system serif/sans fonts. Times New Roman uses the system font where available. To guarantee offline typography, place licensed font files in a `fonts/` directory and add `@font-face` declarations in `style.css`.

## Scope and data quality

- Consonant and vowel feature questions are generated from the IPA inventory arrays in `app.js`.
- Lexical transcription questions currently use the small built-in seed list in `WORDS`; entries are illustrative, not a complete dictionary or authoritative dialect dictionary. Add reviewed entries and variants there to expand coverage.
- The current `descriptionToSymbol` exercise is generated from feature descriptions.
- The audio question type is intentionally not enabled: no audio assets or reliable offline audio source are bundled. Do not treat text-to-speech as a faithful isolated-phoneme recording.
- The app includes basic syllable and process exercises, but these are a prototype and require review/expansion by a phonetics instructor before being used as an authoritative assessment tool.
- Answer aliases are in `aliases` in `app.js`. Expand them for additional languages and accepted terminology.
- All progress and settings remain in browser localStorage; they are not synchronized between devices.

## Customization

Edit `DEFAULT`, `I18N`, `C`, `V`, `WORDS`, `TYPES`, `aliases`, and `NOTES` in `app.js`. Increment the cache name in `sw.js` when deploying an update.
