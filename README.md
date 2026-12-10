# News digest viewer

A static page that shows the latest news digests (up to 5 runs, each with up to 15 stories) produced by
the news crawler, for the magazine's editors. No backend, no build step: plain HTML, CSS and JS.

## How it gets its data

The crawler (separate, private repo) writes `digests.json` to the **`data` branch of this repo**, replacing
the branch with a fresh commit on every run. On GitHub Pages the page fetches
`https://raw.githubusercontent.com/<owner>/<repo>/data/digests.json`, with owner and repo taken from the
page's own address, so forks and renames work unchanged. Before the first crawler run the file does not
exist and the page shows "No digests yet." Raw files are cached for about 5 minutes.

Do not commit to the `data` branch and do not add branch protection to it; that would block the crawler.

All text from the data is inserted as plain text and only `http(s)` URLs become links. Besides its own files
and the data file, the page loads Tailwind (Play CDN, `cdn.tailwindcss.com`) and the Archivo / Space Mono
fonts (Google Fonts). Styling is Tailwind utility classes plus a few CSS variables for the light/dark themes;
the theme follows the system setting and the header button overrides it (saved in the browser).

## Preview locally

Outside `*.github.io` the page loads `sample-digests.json` (fake content) instead:

```
python -m http.server
```

then open http://localhost:8000/ (`fetch` does not work from `file://`).

## Turn on GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root.

## Translating the UI

All labels are in the `L` object at the top of the script in `index.html`.
