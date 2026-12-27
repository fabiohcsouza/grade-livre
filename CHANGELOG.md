# Changelog

What changed for who uses the site, newest first; the same notes are on each
[GitHub release](https://github.com/fabiohcsouza/grade-livre/releases). Up to `v0.35.0` there is one tag per commit,
without notes. What is left is in [TODO.md](TODO.md).

## 0.35.7 (2026-12-27)

- No change on the site: the screenshots of the docs moved to `docs/assets/images/`.

## 0.35.6 (2026-12-27)

- Pages for each institution, professor and area, linked from the footer and from each resource page.
- The Asterisk and Java books open from Internet Archive copies of their original sites, and CMU's database course
  links to its YouTube playlist. A telecom booklet with no working copy was removed.

## 0.35.5 (2026-12-27)

- "Sobre" links the repository, the docs, the issue forms and the maintainer's other projects.
- Two free SIP courses from EduqueA, with certificate: "VoIP e SIP Básico" and "SIP na prática".

## 0.35.4 (2026-12-26)

- edX is in the catalog, under "Plataformas". Nearly every course there can be taken without paying, usually for 7 days;
  graded work and the certificate are paid. The CS50 courses are still listed from the Harvard site.

## 0.35.3 (2026-12-26)

- The privacy page says when the site goes through Cloudflare, which then receives the visitor's IP address and what the
  browser sends to the site. The server detects it by itself.
- "Entrar" no longer flashes in the header while the page loads on a site without sign-in.
- The privacy page and the terms of use show separate dates.

## 0.35.2 (2026-12-26)

- New course: [CS50 AP – Computer Science Principles](https://cs50.harvard.edu/ap/), the high school version of
  Harvard's CS50, 2026–2027 edition.
- The static pages are built with Astro 7.5.2.

## 0.35.1 (2026-12-23)

- The image is published with each release, as `0.35.1` and `latest`, no longer on every merge into `main`.
- The packages used to build the static pages are updated, with the known vulnerabilities in `domutils` fixed. They are
  not part of the image.
- On upgrade: new images have no `sha-<commit>` tag. If `TAG` points to one, change it to a version.
