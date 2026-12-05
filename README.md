# marketcroft-legal

**This repository no longer holds any legal copy. It is four redirect stubs.**

The maintained documents live in the `marketcroft-site` repository and are served from the brand
domain:

| stub here | the real document |
|---|---|
| `index.html` | <https://pikeandmain.app/legal> |
| `privacy.html` | <https://pikeandmain.app/legal/privacy> |
| `terms.html` | <https://pikeandmain.app/legal/terms> |
| `delete-account.html` | <https://pikeandmain.app/legal/delete-account> |

Source for all four: `marketcroft-site/app/legal/*/page.tsx`.

## Why the stubs exist at all

These URLs may still be the ones in the App Store Connect and Play Console listings, which are
edited by hand outside any repository. The stubs keep the old addresses resolving to the right
document until those listings are repointed.

## Three things to know before touching this repo

1. **Pages serves `main` directly.** Build type is `legacy`, source is `main` at `/`. There is no
   build step and no `gh-pages` branch — a workflow that pushed to one was dead machinery and was
   removed. **A merge to `main` publishes instantly**, with no review gate between the merge and
   the live internet.

2. **Never rename or delete this repository.** Its name is inside the published URL
   (`therealmcp.github.io/marketcroft-legal/`). Renaming it breaks every store listing that points
   here, at once, with no redirect.

3. **Do not re-add document text here.** Two copies of a legal document drift, and the stale copy
   is the one someone quotes back at you. The copy that used to be served from here was a strict
   subset of the site's: it never received the SMS program section added for A2P 10DLC carrier
   vetting, and it carried a `Last Updated` date that had been wrong for 89 days. One document,
   one home.

## How the redirect works

GitHub Pages serves static files and cannot return a `301`, so each stub does it three ways, and
all three are load-bearing:

- `<link rel="canonical">` — consolidates search signals onto the real page
- `<meta http-equiv="refresh">` — works with scripting turned off
- `location.replace()` — instant, and keeps the back button working

`delete-account.html` additionally keeps the deletion route and support address visible, because
Google Play requires a reachable account-deletion URL and a reviewer may land on it without
following the redirect.
