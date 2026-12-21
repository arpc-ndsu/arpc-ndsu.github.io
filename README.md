# arpc-ndsu.github.io

The open-research home of the [Agricultural Risk Policy Center](https://www.arpc-ndsu.com/)
at North Dakota State University: publications, software and data.

Live at **https://research.arpc-ndsu.com/** (arpc-ndsu.github.io redirects there)

## Why this repository is named what it is

GitHub serves a repository called `<owner>.github.io` from the **domain root**.
That is the only reason `https://research.arpc-ndsu.com/publications/` works. In a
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
| `_publications/<slug>.md` | one page per publication, front matter only (generated; do not edit) |
| `robots.txt`, `llms.txt` | what crawlers may do, and a plain list of the site in the llms.txt format |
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

Each publication also has **its own page**, `/publications/<slug>/`: cover, authors, buttons
(read, PDF, plain text, DOI), abstract, citation, keywords and JEL codes, and its figures and
tables with their data. The page file, `_publications/<slug>.md`, holds only the slug, title,
description and date; `_layouts/publication.html` draws the rest from `_data/library.json`, and
`_includes/publication-meta.html` adds the head tags search engines read: Google Scholar's
`citation_*` tags, schema.org data, and links to the PDF and the plain-text edition. That page is
the publication's **official (canonical) address**: the library sends its PDF, plain text and
interactive edition back to it. Each card's title on the publications list links to it.

`_data/library.json` and `_publications/` are generated, never edited by hand. They are written by
**`.github/workflows/sync-library.yml`**, which copies the library's `catalog.json` here, writes
the page files (removing those of publications that left the library), commits if anything
changed, and asks Pages to rebuild. It runs every day at 12:17 UTC, an hour after arpc-publisher's
cloud run; whenever arpc-publisher publishes (its `update_site()`: the `904` step of its local and
full runs, and its cloud run); and on demand (Actions > "Sync the publications list" > Run workflow).

So to add or correct a publication, work in arpc-publisher (its release folder, then its local run),
never here. The list itself is `_includes/publication-list.html`: every
entry is written into the page, and the search box and filters only hide rows, so search engines
and readers without JavaScript see every publication.

## Search engines and other tools

- `robots.txt` allows search, and answers that cite the site, but not training
  (`Content-Signal: search=yes, ai-input=yes, ai-train=no`; the crawlers that collect only for
  training are refused). The library's own `robots.txt` (in arpc-publisher's Worker) says the same:
  change both together.
- `llms.txt` lists every publication with its plain-text edition, PDF and page, in the llms.txt
  format (https://llmstxt.org); it is built from `_data/library.json`, so it needs no upkeep.
- `sitemap.xml` (made by `jekyll-sitemap`) includes every publication's page.

## Interactive editions

An interactive edition lives in the library beside its PDF, at
`https://library.arpc-ndsu.workers.dev/<year>/<slug>/`: put it in the publication's release folder
(`interactive-html/<page>.html`) and arpc-publisher carries it there. Render it with that address,
so its relative links work; the library then points its canonical link and `og:url` at the
publication's page here, and Google Scholar's PDF URL at the library's PDF, as it serves it:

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
