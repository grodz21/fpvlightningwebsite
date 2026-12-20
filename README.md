# fpvlightningwebsite
FPV Lightning website (www.fpvlightning.com), served by GitHub Pages from this repo.

- `index.html`, `support.html`, `privacy.html` share `style.css`. No build step, no JavaScript, no web fonts.
- `logo.svg` is the FPV Lightning logo traced from `fpvlightninglogo.png`; `index.html` has the same drawing inline.
- `racecoach/tracks.json` is downloaded by the Gripvox app (published by `npm run publish-tracks` in the app repo): don't move or rename it.
- Gripvox privacy policy: still a lawyer draft in the app repo (`legal/PRIVACY.md`); publish it on `privacy.html` before App Store submission.
