# Reflection (400-600 words)

## From first prompt to launch
This project began with setting up the scope, required sections, four-language support (`kk`, `ru`, `en`, `ja`), group metadata (`Tue, 16 - 19`), and privacy rules for Toleumurat Gulnur (`26B030035`), a second-year Computing and Software Engineering transfer student at KBTU. During iteration, the layout was shaped into an editorial magazine portfolio (`src/index.html`) featuring custom inline SVG visuals, interactive mood/subject/vinyl controls, and a scroll-tracking cat. After preparing the page, I created the InfinityFree hosting account, uploaded `index.html` into `htdocs`, verified the live HTTPS site at `https://gulnur26b030035.rf.gd/`, and organized the repository files and documentation on GitHub for release `v1.0`.

## What I verified
I checked that all eight `data-section` blocks (`intro`, `education`, `subjects`, `activities`, `projects`, `plans`, `contact`, `privacy`) and test attributes (`lang-kk`, `lang-ru`, `lang-en`, `lang-ja`, `menu`) are present, language switching updates both text and `<html lang="...">`, and the `375px` mobile view renders without horizontal scrolling. I also verified that no private data (phone number, address, birth date, grades, or credentials) or unrequested login/contact forms were included.

## Remaining limitations
Because the site is a static client-side portfolio with `has_auth: false`, there is no backend database, user authentication, or persistent server storage. External fonts loaded from Google Fonts require network access and fall back to standard fonts offline.

## Next improvement
In future iterations, I plan to expand documentation for Qoloner and campus activities and connect the portfolio to a personal blog once launched.
