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

## Password

The page asks for a password once; after a correct entry a cookie keeps the browser logged in for 30 days.
Only the SHA-256 hash of the password is in `index.html` (`PASSWORD_SHA256`). To change it, hash the new
password and replace the value (everyone then has to log in again):

```
# Git Bash / macOS / Linux
printf '%s' 'new password' | sha256sum

# PowerShell
$s = [IO.MemoryStream]::new([Text.Encoding]::UTF8.GetBytes('new password')); (Get-FileHash -InputStream $s -Algorithm SHA256).Hash.ToLower()
```

This is a light gate, not real security: the data file on the `data` branch can still be read directly by
anyone who knows the address, if the repo is public.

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
