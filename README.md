# Casa Carolina

Marketing site for **Casa Carolina** — a beachside duplex with a private pool in Carolina, Puerto Rico.

Live site: _added after GitHub Pages is enabled_

## Structure

```
/
├── index.html          # Home / property landing page
├── images/             # All site photography (clean, web-ready names)
├── .nojekyll           # Tells GitHub Pages to serve files as-is
└── README.md
```

This is a single repository designed to hold the **whole site**. To add more
pages later, just drop new `.html` files at the root and link them from the nav
in `index.html`. For example:

```
/about.html
/gallery.html
/properties/second-home.html
```

No build step and no framework — plain HTML/CSS/JS, so any page can be opened
directly in a browser or served by GitHub Pages as-is.

## Deploying (GitHub Pages)

1. Push this folder to a GitHub repository named `CasaCarolina`.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then **Save**.
4. The live URL will be `https://<username>.github.io/CasaCarolina/`.

## Notes

- Content and reviews are sourced from the property's Airbnb listing.
- The "Book" buttons currently point to the Airbnb listing — swap for a direct
  booking link when available.
