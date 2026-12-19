# IPA Master

A no-build, static Progressive Web App for IPA and introductory phonology practice. Free to host; no account or backend is required. Settings and progress are stored locally in the browser.

## Run locally

Service workers require HTTPS or localhost. In this directory run:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. For iPhone installation, deploy this folder to a static HTTPS host such as GitHub Pages, open the URL in Safari, then choose Share → Add to Home Screen.

## GitHub Pages

1. Create a repository named `ipa-master`.
2. Upload the contents of this folder to its root.
3. Open Settings → Pages.
4. Select Deploy from a branch, `main`, `/ (root)`.
5. Open the published HTTPS address in Safari and add it to the Home Screen.

## Updated in this version

- Explicit **All IPA symbols** inventory mode, separate from selected-language mode.
- IPA keyboard appears only for symbol/transcription entry tasks; normal orthographic word and feature-term questions use the normal keyboard or feature selectors.
- Practice uses a compact single-screen phone layout, with no unnecessary prompt text.
- Feature answers can be typed or selected from translated options.
- Feature terminology and chart descriptions are localized in English, German, French, Russian and Hebrew.
- Correct/incorrect feature feedback appears immediately beside each field.
- IPA keyboard includes stress, length, brackets, slashes, combining marks and both `ː` and `:`.
- Separate interface and IPA fonts: Times New Roman, Noto Sans, Noto Serif, New Computer Modern, Google Sans and Inter.
- Consonant and vowel reference charts use articulatory table layouts.
- Practice deck state and current index are preserved when visiting settings and returning.
- Updated blue visual theme and service-worker cache version.

## Offline and fonts

The app shell, built-in exercises, chart and progress are cached locally after the first successful online visit. Google Fonts are requested online; if a chosen font has not been cached by the browser, a system fallback is used offline. For guaranteed offline font availability, add licensed font files under `fonts/` and define local `@font-face` rules.

## Data scope

The current consonant and vowel arrays are a useful core inventory, not an exhaustive reproduction of every IPA extension, diacritic or language-specific allophone. Word transcription questions use a small reviewed-in-app seed list, not a live Wiktionary mirror. Audio exercises are not included because faithful isolated-phoneme recordings are not bundled. Dialect and phonological-process exercises are illustrative and should be expanded with reviewed data before being treated as an authoritative assessment.

## Storage

All settings and progress are stored in browser `localStorage` on the current device. They are not synchronized across devices.
