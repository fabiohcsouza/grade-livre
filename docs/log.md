# Log

One entry per work session, newest first. Decisions are in [decisions.md](decisions.md), what is left in
[TODO.md](../TODO.md).

## 2026-12-27

- Did: badges, current counts and a diagram in the README; new screenshots, since the map had changed; a real catalog
  file and the output of `task validate` in the catalog doc. Why: the README still had the counts of the first weeks.
- Did: "Sobre" links the repository, the docs, the issue forms and the maintainer's other projects, and lost two lines
  written before the site was public.
- Did: the cost of `task videos` in the development doc is the one measured on 2026-12-26.
- Checked: `task check` passes, 107 tests; the new links open; "Sobre" looked at in Firefox at 1280 px, light.
- Left: the broken links the weekly check reports.

## 2026-12-26

- Did: CS50 AP entered the catalog. Why: it was the only current CS50 course missing, against the CS50 site and the
  edX search. The 2025 course for Harvard Law students stayed out: it was an in-person class with deadlines.
- Did: edX entered the catalog as a platform, not course by course. Why: its free access usually ends after 7 days and
  it has no filter for free courses.
- Did: links and the image point to the GitHub account `fabiohcsouza`, and `.mailmap` joins the old author name. Why: the
  account was renamed; GitHub redirects the old repository links, but the old image address no longer downloads.
- Did: Astro 7.5.2, from Dependabot.
- Did: `TODO.md` opens with the order of the work, and lost two outdated counts. Why: it listed what was left, not what
  comes first.
- Did: the privacy page names Cloudflare when the visit comes through it. Why: it receives the visitor's IP address, and
  the page did not say so.
- Did: "Entrar" stays hidden until the server says sign-in is on. Why: it flashed on every visit to a site without it.
- Did: Dependabot no longer opens version updates (`dependabot.yml` removed). Why: the maintainer does not want its
  branches; versions are updated by hand.
- Checked: `task web` and `task check` pass. Of the 14 links that failed on 2026-12-21 with something other than a 403,
  9 open again.
- Left: 5 links still fail and have no official replacement (servers down or with a bad certificate): freetechbooks,
  livroaberto.ibict.br, ccsl.ime.usp.br, campusvirtual.fiocruz.br and 15445.courses.cs.cmu.edu.

## 2026-12-23

- Did: `ci.yml` became `lint`, `test` and `image`; the image is published from the tag of a release, no longer on every
  push to `main`. Why: one version with notes per release, instead of a tag per commit.
- Did: `refresh` runs `image` on the last release instead of building `main`. Why: `latest` must not carry unreleased
  code.
- Did: `task check` covers the format of the Python and the Markdown; ten Python files and the tables of the docs were
  reformatted.
- Did: npm override for `css-select` 7. Why: `npm audit` failed on `domutils` 3.2.2, which `svgo` 4.1.0 brings in.
- Did: `main` only takes pull requests with `lint` and `test` passing, and `v0.35.1` is the first release with notes.
- Checked: `task web`, `task check`, `npm audit` and `actionlint` pass; `image` published `0.35.1` and `latest`.
- Left: the new `refresh` has not run yet; it needs the `YOUTUBE_API_KEY` secret, and the site has no lesson lists
  until then.
