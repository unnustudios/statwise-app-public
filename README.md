# statwise-app-public

The public pages for **Statwise**, an app for learning statistics on iPad: the marketing page,
the support page, the privacy policy and the terms of use that the App Store listing links to.

| Page | File |
|---|---|
| Marketing | [`index.html`](index.html) |
| Support | [`support.html`](support.html) |
| Privacy policy | [`privacy.html`](privacy.html) |
| Terms of use | [`terms.html`](terms.html) |

The app itself is developed in a separate, private repository. This one exists only so those
URLs can be served publicly without the source being public with them.

## How it is served

GitHub Pages, deployed by `.github/workflows/static.yml` on every push to `main`. Plain HTML and
one stylesheet: no Jekyll (hence `.nojekyll`), no build step, no framework, and nothing fetched
from anywhere else. In the repository's settings, Pages must have "GitHub Actions" as its source.

The URLs for App Store Connect:

| Field | URL |
|---|---|
| Marketing URL | `https://unnustudios.github.io/statwise-app-public/` |
| Support URL | `https://unnustudios.github.io/statwise-app-public/support.html` |
| Privacy Policy URL | `https://unnustudios.github.io/statwise-app-public/privacy.html` |
| Terms of use (optional, in the description or the licence field) | `https://unnustudios.github.io/statwise-app-public/terms.html` |

## Changing the policy

The privacy policy says what the app does, and the App Store privacy label ("Data not
collected") and the app's privacy manifest say the same facts in other places. **They have to
agree.** The policy is not edited here on its own: it changes when the app's handling of data
changes, and the date at the top of the page changes with it.
