<p align="center">
  <img src="docs/banner.svg" alt="Gridscape: Turns any GitHub profile into a 3D skyline of its contributions." width="100%">
</p>

<p align="center">
  <a href="https://hjorven.github.io/gridscape/"><b>Play</b></a> ·
  <a href="https://jorven.de">jorven.de</a> ·
  <a href="#run-locally">Run locally</a>
</p>

Turns any GitHub profile into a 3D skyline of its contributions.

## Features

- Takes a username, an `@handle` or any `github.com/...` link, then draws one building per day of the contribution calendar.
- Shows the last 365 days or any calendar year from 2008 on that the contributions API returns. Each view has its own link (`?user=torvalds&year=2024`).
- Six numbers per view: total contributions, longest streak, current streak, best day, share of active days and favorite weekday, plus a weekday bar chart.
- Top 6 languages (by number of repositories) and the 6 most-starred repositories, counted from the user's own public repositories, forks excluded.
- Exports a 1200 x 630 share card and a PNG of the current view, opens the system share sheet where the browser supports it, links to X, Bluesky, LinkedIn and Reddit, and builds a README badge in Markdown.
- Uses GitHub's own contribution colors and follows the site's light or dark mode. A flat 2D grid is one click away and takes over when WebGL is missing.

## The hard part

A year is about 53 weeks wide and only 7 days deep, so the city is a long thin strip, and it has to fit on a wide monitor and on a phone held upright. A fixed camera distance either cuts off the ends or leaves the city tiny. `resetCamera()` in [`js/scene.js`](js/scene.js) projects the eight corners of a box around the city onto the screen and runs a 24-step binary search for the closest distance where all of them stay inside 92% of the width and 86% of the height. On portrait screens the camera looks down the long axis instead, so the city runs into the distance. It runs for every new user or year and on the reset button. A window resize only triggers it when the screen flips between portrait and landscape, so the user's rotation survives.

## Tech stack

- JavaScript (ES modules), no framework, no build step
- Three.js 0.187.0, loaded from jsDelivr through an import map
- No backend: data comes from the GitHub REST API and [github-contributions-api](https://github.com/grubersjoe/github-contributions-api), cached in `sessionStorage` for 10 minutes
- Hosted on GitHub Pages from the `main` branch

## Run locally

Requirements: Python 3 (or any other static file server) and an internet connection for Three.js and the APIs. ES modules do not load from `file://`. Opening `index.html` directly shows the page, but the form does nothing.

```bash
git clone https://github.com/hjorven/gridscape.git
cd gridscape
python3 -m http.server 8000
```

Then open http://localhost:8000.

The GitHub API allows 60 requests per hour per IP without a token. A lookup that is not cached uses two of them (profile and repositories). When the limit is reached, new lookups fail with a message that says how many minutes are left. Profiles looked up in the same tab in the last 10 minutes still load from the cache.

Notes on the data flow, the Content-Security-Policy hash and the hard-coded site URL are in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

## Project structure

```text
gridscape/
├── index.html            page, meta tags, Content-Security-Policy, import map
├── css/style.css         all styles, light and dark mode, breakpoints
├── js/app.js             UI controller: form, URL state, stats, 2D grid, sharing
├── js/api.js             input parsing, fetching, sessionStorage cache
├── js/stats.js           date ranges, grid layout, streaks and other numbers
├── js/scene.js           Three.js skyline, camera fit, hover and tap picking
├── js/share.js           share card, downloads, Web Share API, social links, badge
├── js/palettes.js        GitHub's dark and light contribution colors
├── assets/               favicon, app icons, Open Graph image
├── docs/                 banner and developer notes
├── 404.html              GitHub Pages error page
└── manifest.webmanifest  web app manifest
```

## Credits

Contribution calendars come from [github-contributions-api](https://github.com/grubersjoe/github-contributions-api) by grubersjoe, which reads the public calendar from github.com and caches it for an hour. Gridscape is not affiliated with GitHub.

## License

Released under the [MIT License](LICENSE).

---

<p align="center"><sub>Made in Berlin by <a href="https://jorven.de">Jorven</a></sub></p>
