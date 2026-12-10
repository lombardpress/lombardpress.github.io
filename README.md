# lombardpress.org

The LombardPress brand site: what LombardPress is, and a showcase of its viewers.
It is not a viewer itself. Jekyll, built and served by GitHub Pages from `master`.

## Run it locally

```bash
bundle install
bundle exec jekyll serve
```

The `github-pages` gem in the `Gemfile` pins the same Jekyll and plugins GitHub Pages
uses, so what builds here builds there. Ruby version: `.ruby-version`.

## How it is put together

- `_viewers/*.md`: one file per viewer. Its front matter (title, status, screenshot,
  facts, features, `order`, `featured`) drives the home page cards and the viewer's own
  page at `/viewers/<name>/`. **To add a viewer, add a file here.** Screenshots go in
  `assets/img/viewers/` (1440×900 JPEG). A small home-page card shows `thumbnail` (a tighter
  16:10 crop, e.g. 960×600) or else the screenshot, or else the viewer's `glyph`.
- `index.html`: the home page.
- `_layouts/`: `default` (shell), `home`, `viewer`, `page`, `post` (archived posts).
  `slide` and `dokieli` are the old reveal.js and dokieli layouts, left as they were.
- `_sass/`: the theme. Colors and fonts are tokens in `_tokens.scss`, with a dark set.
  The palette (verdigris and saffron) is kept distinct from scta.info's on purpose.

## Old content

`_posts/`, `slides/`, `events/`, `dokieli/` and `posts/` are kept **only so that old links
resolve**. Nothing on the site links to them; they are marked `noindex` and left out of
the sitemap (see `defaults` in `_config.yml`). They can be deleted later without touching
anything else.

Old product pages redirect to their new equivalents (`redirect_from` in front matter):
`/applications-publications/` → `/`, `/web/` → the Reading Room, `/print/` → Print.

`schema/` is a git submodule of `lombardpress-schema`, published at `/schema/`.
