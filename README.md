# ReproRehab Bootcamp: Pod 5 (Advanced)

Curriculum for the Advanced Pod of the [ReproRehab](https://www.reprorehab.usc.edu/) bootcamp, built as a [Quarto](https://quarto.org) website.

- **TA:** Andrew Hooyman (`hooymana`)
- **Source Repository:** [`hooymana/reprorehab-pod5`](https://github.com/hooymana/reprorehab-pod5)
- **ReproRehab Portal:** [https://reprorehab.github.io/](https://reprorehab.github.io/)

## View the site

The published curriculum is available at:

`https://reprorehab.github.io/2026-pod5/`

## Build locally

1. Install Quarto: <https://quarto.org/docs/get-started/>
2. From the project folder, preview with live reload:
   ```bash
   quarto preview
   ```
3. Render the static site into `_site/`:
   ```bash
   quarto render
   ```

## Deployment

Pushes to `main` automatically render and deploy the site to GitHub Pages via [`.github/workflows/publish.yml`](.github/workflows/publish.yml).

## Structure

- `_quarto.yml` — site configuration (title, navbar, theme)
- `index.qmd` — the curriculum
- `_site/` — rendered output (git-ignored)

## License

Unless otherwise noted, materials in this repository are licensed under [CC-BY-4.0](LICENSE).
