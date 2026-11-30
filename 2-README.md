# Wedding Invitation - دعوة زواج العريس أحمد

Static wedding invitation landing page (Arabic, RTL). No build step.
Design: light theme, teal + gold palette, Amiri typeface, soft geometric motifs and gentle motion.

## Hosting (GitHub Pages)

All files sit in the repository root (flat layout, index.html references files by plain name).
Settings > Pages > Build and deployment > Deploy from a branch > Branch: `main`, folder: `/ (root)`.
The page will be served at `https://<username>.github.io/<repo-name>/`.

## Contents

- `index.html` - the whole page (markup, styles, script).
- `Amiri-Regular.ttf`, `Amiri-Bold.ttf` - Amiri typeface (SIL Open Font License 1.1, from google/fonts).
- `OFL.txt` - the full SIL Open Font License 1.1 text covering the Amiri font files.
- `invitation.jpg` - invitation artwork, used as the og:image (social share preview).
- `music.mp3` - background music (see license below), 96kbps for fast mobile loading.

## Details

- Calendar: all-day event, Friday 25 Dec 2026 (Google Calendar link + .ics download). Edit the `T` object / dates in `index.html` if an exact time is added later.
- Music starts on the first tap (browsers block autoplay); the button at the bottom corner toggles it.
- Countdown targets 2026-12-25T00:00:00+03:00.

## Music license

`music.mp3` is "Desert City" by Kevin MacLeod (incompetech.com),
licensed under Creative Commons: By Attribution 4.0
(https://creativecommons.org/licenses/by/4.0/).
Attribution is included in the page footer.

## Font license

The Amiri font files (`Amiri-Regular.ttf`, `Amiri-Bold.ttf`) are licensed under the
SIL Open Font License, Version 1.1 (https://openfontlicense.org/).
Copyright 2010-2022 The Amiri Project Authors (https://github.com/aliftype/amiri).
The full license text is included in `OFL.txt`. The files are unmodified;
the OFL permits embedding and redistribution with this attribution.
