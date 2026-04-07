# spinner

Static spinner character + verb testing website for GitHub Pages.

## Local preview

Open `index.html` directly in a browser, or run a local static server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## GitHub Pages

This repo includes a Pages workflow at `.github/workflows/deploy.yml`.
On pushes to `main`, GitHub Actions deploys the site, which should be available at:

- <https://mtso.github.io/spinner>
