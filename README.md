# Housen Li’s research homepage

This [Quarto](https://quarto.org/) site adapts [Rob J. Hyndman’s academic website starter](https://github.com/robjhyndman/quarto_website_template).

From this directory, run `quarto preview` to edit and preview the site locally. Run `quarto render` to produce the static site in `_site/`.

On this Mac, you can also run RStudio’s bundled Quarto from the project directory if `quarto` is unavailable in your shell.

```sh
/Applications/RStudio.app/Contents/Resources/app/quarto/bin/quarto preview
```

- Edit `index.qmd` for the homepage statement and contact links.
- Edit the section’s `index.qmd` to update research, software, or teaching.
- Add publications to `publications/records.yml`. Include the publication year, put the public paper URL in `path`, and list one or more Research headings in `categories`. The newest entries also appear on the homepage.
- Change navigation and other site-wide settings in `_quarto.yml`.

For GitHub Pages, the deployable site is the rendered `_site/` directory. The previous hand-written `index.html` is available in Git history.

## AI assistance

OpenAI’s Codex assisted with the Quarto setup, page layouts, publication metadata, and editing the site text. Housen Li supplied the research statement and figures and directed the site’s editorial decisions.
