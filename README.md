# Grade Livre

English · [Português](README.pt-BR.md)

[![lint](https://github.com/fabiohcsouza/grade-livre/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/fabiohcsouza/grade-livre/actions/workflows/lint.yml)
[![test](https://github.com/fabiohcsouza/grade-livre/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/fabiohcsouza/grade-livre/actions/workflows/test.yml)
[![release](https://img.shields.io/github/v/release/fabiohcsouza/grade-livre)](https://github.com/fabiohcsouza/grade-livre/releases)
[![image](https://img.shields.io/badge/image-ghcr.io-2496ed)](https://github.com/fabiohcsouza/grade-livre/pkgs/container/grade-livre)
[![license](https://img.shields.io/github/license/fabiohcsouza/grade-livre)](LICENSE)

Site: <https://gradelivre.dev/>

A curated catalog of free YouTube courses from universities and teachers, in study trails.

Full courses that USP, Unicamp, Univesp, UFMG, MIT, Stanford and others published on YouTube, sorted by subject and
into trails, with spaced-repetition cards. Open books, repositories and platforms come as complements. The site only
indexes: each item leads to the original page and nothing is downloaded. The whole catalog is text in this repository,
and anyone can suggest a resource or a change through an issue.

|              |                                                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------------------------------- |
| Resources    | 2,828: subjects, courses, repositories, practice platforms, books and profiles that give tips                         |
| Subjects     | 137                                                                                                                   |
| Trails       | 46, such as [Programação do zero](https://gradelivre.dev/trails/programming-from-scratch/) (programming from scratch) |
| Review cards | 442, in 17 decks, exportable to Anki                                                                                  |

`uv run task validate` prints the current counts.

![The home page](web/public/link-preview.png)

<p>
  <img src="docs/screenshots/trail-dark.png" alt="A trail, with the module grid" width="49%">
  <img src="docs/screenshots/resource-light.png" alt="A resource page" width="49%">
</p>
<p>
  <img src="docs/screenshots/map-dark.png" alt="The subject map" width="49%">
  <img src="docs/screenshots/phone-home.png" alt="The home page on a phone" width="24%">
  <img src="docs/screenshots/phone-review.png" alt="Card review on a phone" width="24%">
</p>

## Run

Needs [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run task dev        # http://127.0.0.1:8000
uv run task check      # what CI runs
```

Or with Docker only: `docker compose -f docker/compose.dev.yml up --build`.

## How it is built

The catalog is YAML validated by JSON Schema. A script generates the site data, and a minimal FastAPI app serves the
page with a strict CSP. Progress stays in the browser, or in an account when sign-in is on (Google or GitHub, SQLite).
Astro generates one static, indexable page per subject, trail and resource next to the single page (`uv run task web`);
the next version moves the rest of the interface to it. The tag of a release publishes the production image to GHCR.

```text
YAML (catalog/, trails/, decks/) ──► validation ──► data.json ─┬─► single page (search, map, trails, review)
                                                               └─► Astro: one page per trail, subject and resource
                                                                        │
                                                 visitor ──► FastAPI ◄──┘
```

## Docs

| Document                             | What it has                                                       |
| ------------------------------------ | ----------------------------------------------------------------- |
| [Architecture](docs/architecture.md) | the path of the data and of a request, the code, the next version |
| [Catalog](docs/catalog.md)           | what gets in, the fields, duplicates, the YouTube queue           |
| [Development](docs/development.md)   | tasks, YouTube scripts, how to change the interface               |
| [Design](docs/design.md)             | colors, type, the grid, text rules                                |
| [Security](docs/security.md)         | what is implemented; rules in [SECURITY.md](SECURITY.md)          |
| [Decisions](docs/decisions.md)       | stack, names, sources, rules                                      |
| [TODO](TODO.md)                      | what was left for later                                           |

## Contribute

Suggest a resource, adjust a trail or propose cards through the [issue forms](https://github.com/fabiohcsouza/grade-livre/issues/new/choose). To change the catalog directly, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

The code is under the [MIT License](LICENSE). The catalog data (`catalog/`, `trails/`, `decks/`) is under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit Grade Livre with a link to this repository. The indexed resources belong to
their authors and institutions; the open lists the trail sequences follow are credited in each trail's `sources` and
on the site's "Fontes" page.
