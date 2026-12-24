# Juanito Manaday — Portfolio

A client-facing personal portfolio for Juanito Manaday.

## Site

The static website lives in `public/`. It uses plain HTML and CSS and has no build step or runtime dependencies.

To preview it locally from the repository root:

```powershell
python -m http.server 4173 --directory public
```

Then open `http://localhost:4173`.

## Cloudflare Pages

Deploy `public/` as the Pages build output directory with no build command. The `_headers` file sets basic security headers.
