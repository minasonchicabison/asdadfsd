# minason-gate

Single-file SVG gate for [minason.online](https://minason.online), served through jsDelivr.

## Files

| File | Purpose |
| --- | --- |
| `minason.online.svg` | The gate. Runs the Minason Web shell inside an SVG and loads the live site's scripts and styles. |
| `.github/workflows/purge-jsdelivr.yml` | Clears jsDelivr's cache whenever you push a change to an `.svg`. |

## Link

Replace `YOUR_USER` and `YOUR_REPO` with your GitHub username and this repo's name:

```
https://cdn.jsdelivr.net/gh/YOUR_USER/YOUR_REPO@main/minason.online.svg
```

Pin to a commit for an instant, permanent link: `.../YOUR_REPO@<commit-sha>/minason.online.svg`

Manual purge: `https://purge.jsdelivr.net/gh/YOUR_USER/YOUR_REPO@main/minason.online.svg`

## How it works

- The SVG uses a `foreignObject` with an inline HTML shell (styles, themes, boot screen).
- On load it fetches the live `index.html` from `https://minason.online/` (backup: `https://minasonchicabison.github.io/`) and imports the current build's scripts and stylesheets, so rebuilding the site never breaks the gate.
- Off-site, a `<base>` tag points root-relative requests at the real site.

## Limitation

The proxy relies on a service worker, and browsers only allow those from the page's own origin. From `cdn.jsdelivr.net` the UI loads, but proxying will not work. For full functionality, host the file on `minason.online` itself.

## Setup

1. Create a new **public** repo on GitHub (jsDelivr only serves public repos).
2. Upload these files to the repo root, keeping the `.github/workflows/` folder.
3. Open the link above.
