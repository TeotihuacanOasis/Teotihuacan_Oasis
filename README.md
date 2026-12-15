# Teotihuacan Oasis

A responsive static landing page for the car wash, trailer park, and parking business.

## Preview locally

Open `index.html` in a browser, or run a local static server from the repository root:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**.
2. Review the remaining “Coming soon” information in `index.html` and add verified public contact and service details.
3. Merge the site changes into `main`. The workflow in `.github/workflows/pages.yml` will deploy the site.
4. Check the published page, including its mobile layout, before sharing it with customers.

The page includes the supplied address and car wash hours. It intentionally does not invent a phone number, email address, prices, or unconfirmed trailer park and parking details; add those before treating the website as fully launch-ready.
