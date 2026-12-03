# hatian-link

The page a phone camera opens when it scans a Hatian QR. It opens Hatian if it's installed, and
otherwise shows the join code and where to get the app.

It lives in its own **public** repo, because GitHub Pages is free for public repos and this page
has nothing secret in it. The app expects it at:

    https://danielbalubar.github.io/hatian-link/

(set in `src/lib/webLink.ts`).

## Put it online

1. On GitHub, create a new **public** repo named `hatian-link` with no README.
2. Upload `index.html` from this folder.
3. In the repo, go to Settings, Pages. Under "Build and deployment", pick "Deploy from a branch",
   branch `main`, folder `/ (root)`. Save.
4. After a minute, open `https://danielbalubar.github.io/hatian-link/#c=ABCD2345`.
   It should show the code ABCD-2345.

## Policy pages

`privacy.html`, `terms.html` and `delete.html` (with `site.css`) are the Privacy Policy, Terms of Service and
the account deletion page. The stores ask for these links:

- Privacy Policy: `https://danielbalubar.github.io/hatian-link/privacy.html`
- Account deletion (Google Play): `https://danielbalubar.github.io/hatian-link/delete.html`

Upload all four files next to `index.html`. When you change a policy, update the "Last updated" date.

## After Hatian is in the stores

Paste the store links into `APP_STORE_URL` and `PLAY_STORE_URL` at the bottom of `index.html`.
