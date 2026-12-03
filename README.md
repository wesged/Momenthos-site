# Momenthos site (moved)

The Momenthos guide, support page and privacy policy now live on the Geddes Solutions site, in the `wesged/geddes-solutions-site` repo:

- Overview: https://geddessolutions.com/momenthos/
- Privacy Policy: https://geddessolutions.com/momenthos/privacy
- Support: https://geddessolutions.com/momenthos/support

This repo now only serves redirects, so the old URLs at `https://wesged.github.io/Momenthos-site/` (which App Store Connect still points to) keep working. Each old page in `site/` sends visitors to the same page on the new site, and `site/404.html` catches any other path. Pushing to `main` deploys `site/` to GitHub Pages.

Once a Momenthos release has updated its App Store Connect URLs to geddessolutions.com, this repo can be archived. Keep it until then.
