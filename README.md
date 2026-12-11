# Mclean App Studio website

Privacy policies, support and data-deletion pages for each app, served by GitHub Pages.

- Contact email: `email:` in `_config.yml` (used on every page).
- App list on the home page: `_data/apps.yml`.
- Each app: `apps/<app>/` with `privacy/`, `support/` and `delete-account/`.
- Edit the Markdown files, commit, push: the site rebuilds in about a minute.

## Adding your own domain later
1. Buy the domain (e.g. mcleanappstudio.co.uk).
2. At the domain company, add four A records for the bare domain pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, and a CNAME for `www` pointing to `davehudson67.github.io`.
3. In this repo: Settings → Pages → Custom domain → enter the domain, save, then tick "Enforce HTTPS" once it appears.
Old github.io links redirect to the new domain automatically.
