# Jarwine

A small, Wikipedia-inspired, community-editable information source hosted with GitHub Pages. The website is an original implementation and does not copy Wikipedia's content or branding.

## Enable GitHub Pages

In the repository, open **Settings → Pages** and set the build and deployment source to **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub will publish the site at `https://sourcedomain.github.io/jarwine/` (allow a few minutes for the first deployment).

## Article storage and editing

- The static site is served from this repository by GitHub Pages.
- Public articles are JSON files in `articles/`; the site reads them using GitHub's public Contents API.
- To create or edit an article from the site, provide a GitHub fine-grained personal access token restricted to this repository with **Contents: read and write** permission. Saving creates a commit in this repository.
- The token is used only in the current page session and is not stored in `localStorage` or committed. Use a short-lived, narrowly scoped token; never paste a token into an untrusted site.
- Visitors can read and search without a token. Writes require repository permission, and GitHub may enforce API rate limits.

The editor stores article text as plain text with `##`/`###` headings and `- ` list items. No raw HTML is rendered.
