# libergot — app website

Static site published with GitHub Pages: <https://benjamingott.github.io/>.
Plain HTML and one stylesheet, no build step. The site is in English, with
French versions of the app pages.

| Page | Path |
| --- | --- |
| Home | `/` |
| MyBookmark | `/mybookmark/` |
| MyBookmark — privacy policy | `/mybookmark/privacy/` |
| MyBookmark, in French | `/mybookmark/fr/` |
| MyBookmark — privacy policy, in French | `/mybookmark/fr/privacy/` |
| Matcha Rush (in development) | `/matcha-rush/` |
| Matcha Rush — privacy policy | `/matcha-rush/privacy/` |
| Matcha Rush, in French | `/matcha-rush/fr/` |
| Matcha Rush — privacy policy, in French | `/matcha-rush/fr/privacy/` |
| Archipop (in development) | `/archipop/` |
| Archipop — privacy policy | `/archipop/privacy/` |
| Archipop, in French | `/archipop/fr/` |
| Archipop — privacy policy, in French | `/archipop/fr/privacy/` |

The app pages have an EN | FR switch in the header.
Screenshots live in `assets/img/<app>-screens/` (English) and `…/fr/`
(French). MyBookmark's come from `tool/screenshots` in its repository.

MyBookmark has a presentation video in `assets/video/mybookmark-en|fr.mp4`
(and `.webm`), shown in the `.trailer` section with a poster image, made by
`tool/screenshots/video.py` in its repository.

Matcha Rush has the same six screenshots as its Google Play listing, in
`assets/img/matcha-rush-screens/` (`fr/` in French), and a 21-second video,
`assets/video/matcha-rush-en|fr.mp4`. They come from `tool/store/` in its
repository (`visuels.js` and `videos.py`), resized to 1280 × 720 WebP and
re-encoded for the web.

Matcha Rush isn't released yet: a `.badge` says so on the home page and on
its page. Remove it, and add the Google Play link, at release. Its privacy
policy comes from `tool/store/confidentialite/` in its repository.

Old paths redirect to the current ones: `/biblivre/…` (the app's first name)
and `/mybookmark/confidentialite/` (the French privacy URL).
`/matcha-rush/confidentialite/` forwards to the French privacy policy.
`/archipop/confidentialite/` does the same for Archipop.

Archipop isn't released yet either: same `.badge`, and the same Google Play
link to add at release. Its screenshots (six in English, seven in French) and
its 30-second video are the ones made for its Google Play listing, resized to
720 × 1280. The game shows its privacy policy in its settings
(`confidentialite.html` in its repository): change both together.

## Adding an app

1. Copy the `mybookmark/` folder under the new app's name, then adapt the text
   and the icon (`assets/img/`).
2. Add its card to the `.apps` list in `index.html`.

## Custom domain

To move to your own domain: *Settings → Pages → Custom domain*, then add a
`CNAME` record pointing to `benjamingott.github.io` at your registrar. Links
are root-relative (`/mybookmark/…`) and keep working. Remember to update the
privacy policy URL in the Play Console and on Meta.
