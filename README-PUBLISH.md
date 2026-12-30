# Austin Taylor Photography — publish package for austintaylor.uk

Approved design, ready to publish. This package is the whole site:
`index.html`, `assets/` (photos, SF Pro Text fonts, and the editable
`assets/content/content.json`), and `admin/` (the Decap CMS editor).

## Publish steps (free: GitHub + Cloudflare Pages + Decap CMS)

1. Create a free GitHub account (if needed) and a repository named
   `austintaylor-uk`. Upload everything in this package to the repo root
   (so `index.html` and `admin/` sit at the top level).
2. In `admin/config.yml`, replace `YOUR-GITHUB-USERNAME` with the GitHub
   username.
3. In Cloudflare: Workers & Pages → Create → Pages → Connect to Git →
   pick the `austintaylor-uk` repo. Framework preset: None. Build command:
   leave empty. Build output directory: `/`. Deploy.
4. In the Pages project → Custom domains, add `austintaylor.uk` and
   `www.austintaylor.uk`. Cloudflare will move the domains from the old
   Worker to the new site. Keep the old Worker until the new site loads
   correctly on both addresses, then it can be deleted.
5. Editing login: Decap CMS signs in with GitHub. Deploy the free
   `sveltia-cms-auth` Cloudflare Worker, create a GitHub OAuth App pointing
   at it, put the OAuth client ID/secret in the worker, then uncomment
   `base_url` / `auth_endpoint` in `admin/config.yml` with the worker URL.
   After that, editing is at https://austintaylor.uk/admin — log in with
   GitHub, edit, Publish. Each publish commits to GitHub and Cloudflare
   redeploys automatically in about a minute.

Until step 5 is done the site itself is fully live; only the /admin login
waits on the OAuth setup. The in-page "Edit site" button previews edits
and can download an updated `content.json`.

## What you can edit at /admin (and in the in-page editor)

- Your name, the line under it, hero line and hero photo, tagline
- Menu labels (Home / Featured / Albums)
- Section headings and intros (Selected work, The albums, All albums)
- Footer name and footer line
- Every album: title, date, credit lines, cover photo, and album order
  (drag in /admin; move up/down in the in-page editor)
- Add, delete and reorder albums (keep the `home` and `featured` entries)
- Home page and Featured page content, including which album each photo opens
- Every photo: add, remove, reorder, caption, link-to-album, video ID

## What is not editable there

Layout, colours (red #dc1a22), SF Pro Text fonts, letter-spacing (0.01em)
and code — those stay as approved and are changed by editing the site files.

## Notes

- Three Featured videos still stream from Wix hosting, so the Wix site
  needs to stay up for those to play.
- Do not rename existing album slugs (web addresses) in /admin, or links
  to those albums will break.
- New photos uploaded in /admin are stored in the GitHub repo under
  `assets/img/` — you own everything, nothing is locked into Wix.
