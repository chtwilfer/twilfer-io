# twilfer.io

Static, bilingual (DE/EN) website for <https://www.twilfer.io>, served by GitHub Pages. Plain HTML and CSS, no build step.

## Structure

```
index.html        language chooser (redirects by browser language)
de/ en/           pages per language: index, cv, planeship, events, impressum, datenschutz
assets/           css/style.css, img/
404.html, robots.txt, sitemap.xml, CNAME
.github/workflows/deploy.yml
```

## Local preview

```
python -m http.server 8000
```

## Deployment

Every push to `main` is deployed by the GitHub Actions workflow. In the repository settings, Pages must use "GitHub Actions" as source.

## Open items

- Fill in the `[TODO]` fields in `de/impressum/` and `en/impressum/` (address, phone, VAT ID) and have the legal pages reviewed.
- Previous Jekyll/Academic Pages version: tag `v1-academicpages`, branch `archive/academicpages`.
