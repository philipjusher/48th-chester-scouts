# 48th Chester Scout Group website

A [Hugo](https://gohugo.io) site, edited through [Pages CMS](https://pagescms.org) and published with GitHub Pages.

## Set up

1. Create a new GitHub repository and push this folder to its `main` branch.
2. In the repository, go to **Settings > Pages** and set **Source** to **GitHub Actions**. The workflow in `.github/workflows/hugo.yml` then builds and deploys the site on every push, and nightly.
3. Go to [app.pagescms.org](https://app.pagescms.org), sign in with GitHub and open the repository. The `.pages.yml` file defines what can be edited: home page, sections, news, events, volunteers, contact details and social links.

Saving in Pages CMS commits to GitHub, which triggers a rebuild. Changes are usually live within a couple of minutes.

## Adding photos and logos

Upload them from the image fields in Pages CMS. They are stored in `static/images`. Set each section's colour and logo under **Sections**, and the group logo under **Site settings**.

## Running locally

Install Hugo (extended, 0.147 or newer), then run `hugo server` and open http://localhost:1313.

## Custom domain

Add it under **Settings > Pages**. No change to the code is needed.
