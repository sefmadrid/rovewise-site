# rovewise-site

Support page and privacy policy for the Rovewise app, published with GitHub
Pages.

| File | Address | Used for |
| --- | --- | --- |
| `index.html` | `https://sefmadrid.github.io/rovewise-site/` | Support URL (App Store) |
| `privacy.html` | `https://sefmadrid.github.io/rovewise-site/privacy.html` | Privacy policy URL (App Store and Google Play) |

`privacy.html` is copied from `docs/store/privacy-policy.html` in the app
repository. Change the policy there first, then copy it here with a new
effective date.

## Before publishing

Replace every placeholder:

- `{{SUPPORT_EMAIL}}` in `index.html` and `privacy.html`
- `{{DEVELOPER_NAME}}` in `privacy.html`
- `{{EFFECTIVE_DATE}}` in `privacy.html`

## Publishing

1. Create a public repository named `rovewise-site` on GitHub, with no README.
2. Push this folder to it.
3. In the repository's Settings, Pages, set Source to "Deploy from a branch",
   branch `main`, folder `/ (root)`.
4. Open both addresses once they're live, then use them in App Store Connect
   and Play Console.
