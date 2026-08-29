# Federico Acosta y Lara — website

This is a Quarto website published automatically by Netlify from the `master` branch.

## Where to edit content

- `index.qmd`: homepage and short biography.
- `research.qmd`: research overview and featured work.
- `publications.qmd`: automatic list of peer-reviewed papers.
- `working-papers.qmd`: current projects and working papers.
- `other-works.qmd`: automatic list of book chapters and theses.
- `data.qmd`: automatic list of data and replication resources.
- `cv.qmd`: short CV page.
- `_quarto.yml`: navigation, metadata, footer, and site-wide options.
- `styles.scss`: colors, typography, spacing, and responsive layout.

## Where to add new material

### Published paper

Create a folder at:

```text
articles/YYYY-MM-DD-short-title/
```

Add an `index.qmd` inside it. Copy an existing article as the template. The paper will appear automatically on `publications.qmd`.

### Book chapter, thesis, or other work

Create:

```text
works/YYYY-MM-DD-short-title/index.qmd
```

It will appear automatically on `other-works.qmd`.

### Data or replication material

Create:

```text
data/YYYY-MM-DD-short-title/index.qmd
```

It will appear automatically on `data.qmd`.

### Images and downloadable files

- General images: `assets/images/`
- CV and general downloads: `assets/files/`
- Files that belong to a single paper may be stored beside that paper's `index.qmd`.

Use lowercase filenames without spaces, for example `figure-1.png` or `paper.pdf`.

## Preview locally

Install Quarto, then run:

```bash
quarto preview
```

## Publish

Commit and push changes to `master`. Netlify renders the Quarto project and publishes `_site` automatically.

