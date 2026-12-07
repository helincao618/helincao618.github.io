# helincao618.github.io

Source of [helincao618.github.io](https://helincao618.github.io), the personal academic website of Helin Cao.

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme, and deployed to GitHub Pages by the `deploy` workflow on every push to `master` (built output goes to the `gh-pages` branch).

## Where things live

| Content       | File                                          |
| ------------- | --------------------------------------------- |
| Bio / home    | `_pages/about.md`                             |
| CV            | `_data/cv.yml`                                |
| CV (PDF)      | `_cv/helincao.tex` → `assets/pdf/helincao.pdf` |
| Publications  | `_bibliography/papers.bib`                    |
| News          | `_news/`                                      |
| Site settings | `_config.yml` (email, social links, metadata) |

## Building locally

CI builds with the latest Ruby 3.2.x, the gems pinned in `Gemfile.lock`, and `jupyter` installed. The prebuilt `amirpourmand/al-folio:latest` image referenced in `docker-compose.yml` ships newer gems and does not match `Gemfile.lock`, so build in a matching Ruby environment instead (see `INSTALL.md` for the theme's general instructions).
