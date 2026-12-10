# legal-opinions-using-wayback

Court opinions and federal court filings that cite the Wayback Machine, on a
timeline.

### → **[Explorer](https://internetarchivecanada.github.io/legal-opinions-using-wayback/)**: [Opinions](https://internetarchivecanada.github.io/legal-opinions-using-wayback/) · [Filings](https://internetarchivecanada.github.io/legal-opinions-using-wayback/filings.html)

This repository holds only what the published site needs to run: the two
pages, their scripts and stylesheet, the one image, and the built data files.
It is generated output, not edited by hand — see **Development**, below.

Data comes from [CourtListener](https://www.courtlistener.com/): its case-law
opinions and its RECAP archive of federal court filings.

Co-developed as a collaborative experiment as part of the Internet Archive's
AI Hackathon in October 2026.

## What is counted

An opinion is included when CourtListener's full-text search finds one of
these exact phrases in it: `"web.archive.org"`, `"wayback machine"`,
`"archive.org/web"`. Each record says which phrases matched.

Every count is a floor. An opinion that cites an archived page some other way
— a shortened link, a perma.cc link to a Wayback capture, "Internet Archive"
alone — is not found.

This first version covers **case-law opinions only**, read from the search
API. `data/opinions.json` has 268 opinions, each with quoted-search evidence
of a Wayback citation, in its `evidence` field. The excluded records and why
they were excluded are not published here; see the development repository for
that detail.

Every view of the explorer is a link: `?year=2021`, `?court=cafc`,
`?phrase=wayback%20machine`, `?q=trademark`.

Picking a year opens it month by month: one square per opinion, coloured by
federal court, state court, or federal tribunal or agency. A square names its
case and goes to its card.

The map places each opinion by where the court sits (`?place=CA`). Federal
appeals and other nationwide courts share one button
(`?place=Nationwide%2FOther`).

The filings chart counts RECAP filings matching `"Wayback Machine"` per year,
split by party or court (`data/filings_by_year.json`). It's a separate
dataset, so the opinion filters don't apply to it.

## Federal court filings (RECAP)

### → **[Filings explorer](https://internetarchivecanada.github.io/legal-opinions-using-wayback/filings.html)**

`filings.html` reads `data/filings.json`: 3,349 dockets, each holding the
4,916 matching documents filed on them — a docket opens to the filings
beneath it, the way CourtListener's own RECAP results do. Every view is a
link: `?year=2025`, `?circuit=9th`, `?by=court`,
`?type=Exhibit%20%2F%20attachment`.

A held document's "document" link goes to its archive.org PDF, where one
exists (`data/filings_ia.json`); a held docket links to its archive.org item
first. Each card says which with a "via" line. Everything archive.org does
not hold still links to CourtListener.

The two pages are tabs of one explorer: Opinions and Filings, at the top of
each page. Shared page styling, the tabs included, lives in `site.css`; each
page keeps its own rules in its own `<style>`.

## Press coverage

`data/coverage.json` links opinions to press, commentary and press releases
about them, shown on each card as "In the press," and to Wikipedia articles,
shown in their own "Wikipedia" section below it. `data/filings_coverage.json`
links a docket to a Wikipedia article about the lawsuit, shown on the filings
page the same way.

## Court PDFs in the Wayback Machine

An opinion card links first to the court's own PDF as the Wayback Machine
archived it, "via Wayback Machine, <court>, archived <date>", and keeps a link
to CourtListener beside it (`data/opinions_wayback.json`). The other opinions
link to CourtListener as before.

## Accessibility

Neither page of the explorer, opinions or filings, has single-character
keyboard shortcuts, so it supports
[WCAG 2.1 success criterion 2.1.4, Character Key Shortcuts](https://www.w3.org/WAI/WCAG21/Understanding/character-key-shortcuts.html):
typing in the search box can't trigger anything by accident. It is operated
with standard controls (buttons, links, a search box and select menus), each
with an accessible name, and filter buttons report their state with
`aria-pressed`.

The same note is at the bottom of both pages.

## Running it locally

```bash
python3 -m http.server 8000
```

then open http://localhost:8000/.

## Published from

Published with GitHub Pages from the `main` branch, root folder, at
[`internetarchivecanada/legal-opinions-using-wayback`](https://github.com/internetarchivecanada/legal-opinions-using-wayback),
whose Pages site is the canonical, linked-to URL above. This repository,
`Robin-IA/legal-opinions-using-wayback`, is Robin-IA's own copy of the same
published files.

## Development

This is generated output, not edited by hand. The harvesting and build
scripts (`build/`), the raw research data (`data/sources/`), and the data's
full provenance and known gaps live in the development repository,
[`Robin-IA/legal-opinions-using-wayback-dev`](https://github.com/Robin-IA/legal-opinions-using-wayback-dev) —
open an issue or pull request there to suggest a change, report a data
problem, or collaborate. That repository's README has the full build process.
Robin Fay maintains it.
