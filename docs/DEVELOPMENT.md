# Developer notes

Things that are not obvious from reading one file. For setup, see [Run locally](../README.md#run-locally).

## What happens on a lookup

1. `parseUsername()` in [`js/api.js`](../js/api.js) strips a leading `@`, takes the first path segment of a `github.com` link and checks it against GitHub's username rules (letters, digits and single hyphens, at most 39 characters). Anything else is rejected before a request goes out.
2. `load()` in [`js/app.js`](../js/app.js) fetches the profile (`api.github.com/users/NAME`) and the full contribution history (`github-contributions-api.jogruber.de/v4/NAME?y=all`) in parallel. A new lookup aborts the previous one.
3. If GitHub answers 403 or 429 (rate limit), the whole lookup stops with an error, because the profile is required. The minutes until reset come from the `x-ratelimit-reset` header.
4. The repository list (`/users/NAME/repos?per_page=100&sort=pushed&type=owner`) loads afterwards and never blocks the skyline. If it fails, the language and repository cards show the error and everything else stays.
5. `buildRange()` in [`js/stats.js`](../js/stats.js) turns the history into one entry per day, filling gaps with zero. "Last year" means the 365 days up to the visitor's local date, not UTC.
6. `layoutGrid()` places each day like github.com does: columns are weeks, rows run Sunday to Saturday.

Languages and repositories only cover the 100 most recently pushed repositories, because the list is not paged.

## Caching and storage

| Key | Storage | What | Lifetime |
| --- | --- | --- | --- |
| `gs:profile:name` | `sessionStorage` | trimmed profile | 10 minutes |
| `gs:contrib:name` | `sessionStorage` | contribution days and yearly totals | 10 minutes |
| `gs:repos:name` | `sessionStorage` | own repositories without forks | 10 minutes |
| `gs:site-theme` | `localStorage` | `light` or `dark`, only after the toggle was used | until cleared |

`name` is the username in lower case. The contributions API caches on its side for about an hour, so new commits can take that long to show up.

## URL parameters

| Parameter | Values | Notes |
| --- | --- | --- |
| `user` | GitHub username | `u` works as a short alias |
| `year` | `last` or a four-digit year | default `last`; a year without data falls back to `last` |

The share link and the README badge are built from these. The badge always drops `year`.

The share card and "Download 3D view" use the 3D canvas when it is shown. In 2D mode, or without WebGL, they use a flat grid drawn on a canvas instead.

## How the skyline is drawn

All of this is in [`js/scene.js`](../js/scene.js).

- One `InstancedMesh` holds every day, so all buildings are one draw call. The base plate and the label strip are two more meshes.
- Height: a day with zero contributions is 0.12 units tall. Any other day is `0.37 + (count / max) ^ 0.55 * 9`. The exponent below 1 keeps quiet days visible next to one very busy day.
- Color: the 0 to 4 level from the contributions API, mapped to GitHub's own palette in [`js/palettes.js`](../js/palettes.js).
- Grow-in: each building starts `week * 14 + weekday * 10` milliseconds after the first and takes 700 ms with a cubic ease-out, so the city rises from left to right. Hover and tap picking wait until it is done.
- Devices with a coarse pointer (touch screens) and machines that report 4 CPU cores or fewer, or none, render without shadows and with a pixel ratio of at most 1.75.
- Rendering pauses when the canvas is scrolled out of view or the tab is hidden.
- With `prefers-reduced-motion` the city appears at full height and does not auto-rotate.

## Requests to other servers

The page talks to these hosts, all from the visitor's browser:

| Host | Why |
| --- | --- |
| `cdn.jsdelivr.net` | Three.js module and `OrbitControls` |
| `api.github.com` | profile and repositories |
| `github-contributions-api.jogruber.de` | contribution calendar |
| `avatars.githubusercontent.com` | profile picture, also drawn onto the share card |
| `img.shields.io` | README badge preview |

There are no cookies and no analytics. The Content-Security-Policy in `index.html` allows exactly these hosts. Add any new host there, or the browser blocks it.

## Changing the import map

`index.html` allows its inline `<script type="importmap">` by SHA-256 hash in the Content-Security-Policy. After any change to the import map (for example a new Three.js version), compute the new hash and replace the old `sha256-...` value in the `script-src` list:

```bash
python3 -c "import re,hashlib,base64;s=open('index.html').read();m=re.search(r'<script type=\"importmap\">(.*?)</script>',s,re.S);print('sha256-'+base64.b64encode(hashlib.sha256(m.group(1).encode()).digest()).decode())"
```

If the hash is wrong, the page loads without Three.js and falls back to the 2D grid.

## Moving to another URL

The address `https://hjorven.github.io/gridscape/` is written out in `index.html` (canonical link, Open Graph, Twitter card, JSON-LD), `robots.txt` and `sitemap.xml`. `404.html` uses the path `/gridscape/` for its icon and back link. Change all of them together when the site moves to another repository name or a custom domain.

## Checking a change

There are no automated tests. Before pushing, check by hand:

- a normal user, a user with no contributions and a username that does not exist
- the year buttons and a shared link with `?year=`
- light and dark mode, and the 2D button
- a phone-sized window in portrait and landscape
- "Download share card" and "Download 3D view"
- the browser console stays free of Content-Security-Policy errors
