# static-content

Static website for https://ekros.org, served by GitHub Pages. Plain HTML and one CSS file; no JavaScript, cookies, analytics or external resources.

## Layout

```
CNAME                      custom domain (ekros.org)
.nojekyll                  serve files as-is
404.html                   not-found page
index.html                 developer root page
assets/site.css            shared stylesheet
app/recipe-ledger/         Recipe Ledger (English)
  index.html, privacy/, terms/, delete-data/, responsibility/, contact/, j/
  uk/                      the same seven pages in Ukrainian
```

Pages use absolute paths (`/assets/site.css`, `/app/recipe-ledger/privacy/`) with trailing slashes, so they must be served from the site root.

## Preview locally

From the repository root:

```
python -m http.server 8000
```

Then open http://localhost:8000/.
