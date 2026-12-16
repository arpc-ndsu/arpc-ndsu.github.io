# arpc-ndsu.github.io

The open-research home of the [Agricultural Risk Policy Center](https://www.arpc-ndsu.com/)
at North Dakota State University: publications, software and data.

Live at **https://arpc-ndsu.github.io/**

## Why this repository is named what it is

GitHub serves a repository called `<owner>.github.io` from the **domain root**.
That is the only reason `https://arpc-ndsu.github.io/publications/` works. In a
repository with any other name the same files would serve one level down, at
`/arpc-ndsu/publications/`, and every absolute link in the site would be wrong.
Do not rename it.

## How it is built

A vendored [academicpages](https://github.com/academicpages/academicpages.github.io)
Jekyll site, built by **GitHub Pages' own Jekyll**. There is no build step to
run and no CI to maintain: push to `main` and GitHub publishes it.

The theme's machinery lives in `_layouts`, `_includes` and `_sass` and is not
usually edited. Everything the site actually says comes from:

| File | Holds |
|---|---|
| `_config.yml` | site title, description, the sidebar identity |
| `_data/navigation.yml` | the top navigation |
| `_data/library.json` | every publication: the ARPC library's catalog (generated; do not edit) |
| `_data/software.yml` | the Software and Tools page |
| `_data/datasets.yml` | the Data page |
| `index.md` | the home page |

### Previewing locally

```
bundle install
bundle exec jekyll serve
```
Then open <http://localhost:4000>. The `github-pages` gem pins Jekyll and every
allowed plugin to the versions GitHub runs, so what you see locally is what will
be published.

## The publications page

The page lists every publication in the **ARPC library**
(<https://library.arpc-ndsu.workers.dev>), newest first, from `_data/library.json`: the library's
catalog, with each publication's links (PDF, cover, interactive edition) at the library. This site
keeps **no copies** of the files; every link points at the library.

`_data/library.json` is generated, never edited by hand. Two things write it, byte for byte the
same:

- **arpc-publisher**'s `data-raw/scripts/903_link_io_site.R`, after it publishes the library
  (`902`): then commit and push this site;
- **`.github/workflows/sync-library.yml`**, every night at 07:17 UTC and on demand (Actions >
  "Sync the publications list" > Run workflow), which copies the library's `catalog.json` here,
  commits it if it changed, and asks Pages to rebuild.

So to add or correct a publication, work in arpc-publisher (its release folder, then `005` and
the scripts after it), never here. The list itself is `_includes/publication-list.html`: every
entry is written into the page, and the search box and filters only hide rows, so search engines
and readers without JavaScript see every publication.

## Interactive editions

An interactive edition lives in the library beside its PDF, at
`https://library.arpc-ndsu.workers.dev/<year>/<slug>/`: put it in the publication's release folder
(`interactive-html/<page>.html`) and arpc-publisher carries it there. Render it with that address,
so its canonical link, link preview and Google Scholar's PDF URL are right:

```r
arpcEditor::render_arpc_interactive(
  report_dir,
  output = ".../interactive-html/arpc-report-2026-07.html",
  url    = "https://library.arpc-ndsu.workers.dev/2026/arpc-report-2026-07/",
  pdf    = "arpc-report-2026-07.pdf",
  doi    = "10.22004/ag.econ.XXXXXX")
```

`pdf` is the library's file name for the PDF (`<slug>.pdf`): it is joined onto `url` to build the
absolute `citation_pdf_url` that Scholar requires.
