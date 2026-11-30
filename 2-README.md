# Wedding Invitation - دعوة زواج العريس أحمد

Static wedding invitation landing page (Arabic, RTL). No build step.

## Hosting (GitHub Pages)

All files sit in the repository root (flat layout, index.html references files by plain name).
Settings > Pages > Build and deployment > Deploy from a branch > Branch: `main`, folder: `/ (root)`.
The page will be served at `https://<username>.github.io/<repo-name>/`.

## Contents

- `index.html` - the whole page (markup, styles, script).
- `band-top.jpg`, `band-bottom.jpg` - decorative animated bands.
- `invitation.jpg` - invitation artwork, also the og:image.
- `music.mp3` - background music (see license below).
- `NotoKufiArabic-*.ttf`, `NotoNaskhArabic-*.ttf` - embedded Arabic web fonts (OFL licensed, from Google Fonts).

## Details

- Calendar: all-day event, Friday 25 Dec 2026 (Google Calendar link + .ics download). Edit the `T` object / dates in `index.html` if an exact time is added later.
- Music starts on the first tap (browsers block autoplay); the button at the bottom corner toggles it.
- Countdown targets 2026-12-25T00:00:00+03:00.

## Music license

`music.mp3` is "Desert City" by Kevin MacLeod (incompetech.com),
licensed under Creative Commons: By Attribution 4.0
(https://creativecommons.org/licenses/by/4.0/).
Attribution is included in the page footer.
