# Building an Economy

Brian Boran Zhang · Established December 2026

## Local preview

Install [Quarto](https://quarto.org/docs/get-started/) and run these commands from the project root.

```sh
quarto render --to html
quarto preview
```

The rendered site is in `_book/`. RStudio's bundled Quarto can also render and preview the project. Open `index.qmd` in RStudio and choose **Render**.

## Adding a chapter

1. Add a `.qmd` file under `chapters/` and list it under `book.chapters` in `_quarto.yml`. Use the headings in `chapters/business-cycle-measurement.qmd` as a starting point.
2. Add cited works to `references.bib` and cite them as `[@citation-key]`. Put an empty `#refs` fenced div under References to place the bibliography.
3. Write equations in LaTeX. Use Quarto labels such as `#eq-`, `#fig-`, and `#tbl-` for cross-references. Store publishable figures under `figures/` and link them from the chapter. Quarto HTML supports static figures and interactive outputs such as Plotly.

The book builds as HTML today. To add PDF later, configure Quarto's PDF format and install a LaTeX distribution such as TinyTeX.

## Python and Jupyter

Use Python 3.12 or 3.13. The current text-only pages can be rendered without Python.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export QUARTO_PYTHON="$PWD/.venv/bin/python"
quarto check jupyter
jupyter lab notebooks
```

Put reusable model code in `models/`, experiments in `notebooks/`, and data preparation scripts in `scripts/`. To execute Python in a chapter, add `jupyter: python3` to its front matter and use `{python}` code cells. Quarto runs chapter code from the project root and folds source code in the HTML output.

Compute locally with `quarto render chapters/<chapter>.qmd`. Re-run the chapter after changing inputs or scripts. Commit its reviewed `_freeze/` outputs with the chapter so the publishing workflow can reuse them. Review figures, tables, and frozen outputs for any restricted data before committing.

## Data and reading notes

Keep U.S. observations under `data/raw/` and derived CSV or Parquet files under `data/processed/`. Both directories are local by default. Record the source URL, series definition, transformations, download date, sample range, and vintage in `data/metadata/series.csv`. Version the metadata and processing scripts in Git and keep source snapshots locally by vintage or retrieval date. Store API keys in environment variables. Publish only data and outputs you have permission to redistribute.

Add reading notes as `.qmd` files in `reading-room/`, list them under `book.chapters` with the Reading Room, and link to them from its index. Cite and link to papers at their source.

## Publishing on GitHub Pages

Push the source to the standalone `building-an-economy` repository. In **Settings → Pages**, select **GitHub Actions** as the publishing source. From **Actions → Publish workbook**, run the workflow on `main`. The workflow renders the book and deploys `_book/`. Run it again when ready to publish an update.

Expected site URL: <https://boranzzz.github.io/building-an-economy/>
