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
2. Confirm the public business details in `index.html`, especially the address, phone number, car wash hours, and trailer park rates.
3. Add verified parking information if it should be advertised.
4. Merge the site changes into `main`. The workflow in `.github/workflows/pages.yml` will deploy the site.
5. Check the published page, including its mobile layout, before sharing it with customers.

The page includes the supplied address, contact number, car wash hours, and trailer park rate. Confirm the details are accurate before publishing; parking information is still marked as coming soon.
