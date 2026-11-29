# Notes from the Stack

Personal calculator website at https://jacober-calc.github.io/, built with Zensical.

## Local tools and storage

Run commands from this repository using `site.sh`. The launcher sets local cache,
configuration, data, state, Python bytecode, and temporary directories before
running the tools. No shell startup files or global Python packages are changed.
Package download caching is disabled.

- `.venv/`: Zensical, pip, and Python dependencies.
- `.local/`: tool caches, configuration, state, and temporary downloads.
- `.cache/`: Zensical's project build cache, if generated.
- `site/`: generated website output.
- `docs/`: Markdown pages, articles, and images.
- `zensical.toml`: site settings and navigation.
- `requirements.txt`: pinned versions of website tools and dependencies.

Generated files and installed tools are ignored by Git. The environment uses the
existing system Python 3.14 and its standard library; Python itself is not bundled
or modified. This is a local installation, not a portable Python distribution.
Use the launcher instead of invoking pip or Zensical directly to preserve these
storage settings.

## Setup

The tools are already installed in this checkout. To recreate them after cloning
on a machine with Python 3.14, run:

```sh
./site.sh setup
```

Setup downloads pip from the Python Packaging Authority only if needed, installs
it inside `.venv/`, and removes its temporary installer. It then installs the pinned
requirements from PyPI. All downloaded files are stored inside this repository.

## Preview and build

```sh
./site.sh serve
```

Open the local address printed in the terminal, normally http://127.0.0.1:8000/.
Press Ctrl+C to stop the server.

If the browser opens through VS Code's remote browser helper and refuses the
localhost connection, serve on the computer's network interface instead:

```sh
./site.sh serve --dev-addr 0.0.0.0:8002
```

Open `http://<computer-IP>:8002/` using the repository computer's local network
address. Keep the terminal running while viewing the site. This preview is also
reachable by other devices on that network.

```sh
./site.sh build --strict
```

The generated website is written to `site/`.

## Writing articles

Add Markdown files beneath `docs/articles/`. Link them from `docs/index.md`, and
add entries under the appropriate section in `nav` in `zensical.toml`.
Edit an existing Markdown file whenever an article needs updating. No blog plugin
is required. Record the publishing date in front matter (`date: YYYY-MM-DD`), in
the visible article header, and in the homepage entry; keep the three consistent.

Every post must have relevant **hardware tags** and **exactly one category**.
Use calculator model names in front-matter `tags` and place the article in its
single category's navigation group and overview. Do not add subject, software,
project, or free-form tags such as RPN, rpnCE, or Sheets47. Every displayed
hardware tag and category must be a link to its browse destination.

The **Test article** note is reserved for explicitly requested test posts. The
current ten-post layout corpus has `test_article: true` in front matter.
Ordinary posts omit that flag and have no test note in either their homepage
date column or article header. Do not copy the `article-entry__status` or
`article-label` markers when creating an ordinary post from a sample.

## Navigation sections

Articles are grouped by purpose using native navigation sections:

| Section | Purpose | Current test corpus |
| --- | --- | --- |
| Guides | Step-by-step operating help | 3 articles: dates, precision, and the rpnCE introduction |
| Experiments | Reproducible calculations and reference results | 4 articles: Collatz, Chess960, orbits, and the logistic map |
| Development Notes | Design, implementation, and validation notes | 3 articles: unit values, the Sheets47 worksheet, and undo history |

Each section has an overview page under `docs/sections/`. The native
`navigation.sections` feature groups an Overview link and the section's articles
under a labelled heading. Add new articles to both their section overview and
its `nav` group. Existing article paths stay under `docs/articles/` regardless
of their section.

The homepage keeps a single chronological article list. Its article section
labels link to the overview pages. Hardware tags provide a separate way to browse by calculator
model. A Releases section can be added when there are release articles to list.
The two calculator keys below the LCD lead to the hardware index and
`docs/categories.md`, which provides an overview of the navigation sections.
Update that category page when adding or changing sections.

## Homepage article index

The homepage in `docs/index.md` uses a DM32-inspired calculator case, with an LCD
introduction, key-style links, and an article list ordered newest first.
Each entry has an ISO date in its `<time datetime="...">`, a readable date, a linked
article heading, a short description, relevant hardware tags, and one category.
Keep descriptions to one or two sentences. Hardware tags link to the hardware
index and the category links to its section overview. Do not include unlinked
labels or other kinds of tags.

To add an article, create its Markdown file under `docs/articles/`, add an
`<article class="article-entry" markdown="1">` entry inside the homepage's
`article-index` section, and add the article to `nav`
in `zensical.toml`. Replace the entire `article-index__empty` container when adding
the first entry. Keep the section's `articles` anchor for direct links to
the article list. Each entry uses these classes:

- `article-entry__meta`: date, plus the test note only for explicitly marked test posts.
- `article-entry__body`: linked heading and short description.
- `article-topics`: hardware links (`hardware-tag`) and one category link (`article-category`).

The list uses the site's existing Markdown and CSS support; it needs no additional
packages or scripts.

## Hardware tags

Zensical's native tags implementation is enabled with `[project.plugins.tags]`.
Use article front matter to name relevant calculator models, for example:

```yaml
tags:
  - DM32
  - DM42n
```

Use **TI-84 Plus CE** and **HP-32SII** as the spellings for those models. Keep hardware tags separate
from software/platform names such as DMCP5, C47, R47, rpnCE, and Sheets47.
Tag models discussed in an article, including development targets; a tag alone
does not describe release or hardware-validation status.

The native `<!-- material/tags -->` directive in `docs/hardware.md` automatically
groups articles by hardware and supplies the destinations for article tag links.
Tags also appear in the search index. The homepage's hardware links are written
in `docs/index.md`; update them to match article front matter when editing the
homepage summaries. The single category link is independent of hardware tags;
do not add plain-text subject labels.

## Test articles

Ten sample articles populate the homepage, section overviews, native hardware
listings, navigation, and search. All ten are labelled **Test article**. Their
publishing dates are deliberately simulated layout fixtures, distributed at
varied intervals between **1 September and 29 November 2026**, with the homepage
and category overviews ordered newest first. They are not historical release or
validation dates. Project sources were reviewed on 29 November 2026.

| Fixture date | Article | Formatting demonstrated |
| --- | --- | --- |
| 29 Nov | [Undo should remember what saved means](docs/articles/undo-that-remembers-a-save.md) | State-transition table, host screenshot, tabs, expandable memory note, and checklist |
| 12 Nov | [A graphical worksheet on the DM32](docs/articles/sheets47-a-graphical-worksheet.md) | Screenshot tabs, worksheet example, SVG architecture diagram, and reusable diagram source |
| 4 Nov | [A measurement is more than a number](docs/articles/a-measurement-is-more-than-a-number.md) | Unit-aware arithmetic table, screenshot, error tabs, and conceptual value representation |
| 29 Oct | [One equation, four very different behaviours](docs/articles/logistic-map-order-and-chaos.md) | Plot, comparison table, iteration tabs, Decimal code, and downloadable reference iterates |
| 21 Oct | [Higher orbit, slower satellite, longer wait](docs/articles/circular-orbits-and-altitude.md) | Two-hardware comparison, formulas, plot, result table, and CSV download |
| 13 Oct | [Bringing the RPN stack to the TI-84 Plus CE](docs/articles/rpnce-stack-on-the-ce.md) | Calculation walkthrough, tabs, still screenshot, expandable animation, and result report |
| 2 Oct | [A chess position you can send as a number](docs/articles/chess960-from-a-number.md) | Decode diagram, compact output tables, tabs, and all 960 reference positions as CSV |
| 27 Sep | [What the last digit on the screen can tell you](docs/articles/display-digits-and-working-precision.md) | Three hardware tags, screenshot, format tabs, and a Decimal precision example |
| 13 Sep | [Following 27 through the Collatz sequence](docs/articles/collatz-on-the-dm32.md) | Physical keys, LCD results, tables, tabs, warning, plot, Python, footnote, and CSV download |
| 1 Sep | [Dates are not decimal numbers](docs/articles/dates-are-not-decimal-numbers.md) | Two hardware tags, key sequence, date and time tables, tabs, and a range note |

Each article links to the public project documentation supporting it.
The Sheets47 article distinguishes the design baseline on `main` from development
on `dev`, and identifies the screenshots as host output. Images are copied from
the existing project repositories except the simplified architecture SVG, which
is drawn for the article. `docs/downloads/collatz-reference.csv` contains the five
worked reference cases; it is published with the site and explicitly included in
Git. Additional CSV files provide circular-orbit reference calculations, logistic
iterates, and all 960 Chess960 arrangements. These are independently generated
reference data, not hardware captures. New images reuse the corresponding
projects' existing figures and screenshots, with credit in the articles.
No extra browser scripts or remote diagram services are required.

## Article formatting

The site takes its theme from the physical SwissMicros DM32 calculator, using the
reference images in `assets/dm32.jpeg` and `assets/DM32.png`: graphite surfaces,
a warm grey LCD with dark monospace text, bevelled black keys, and orange and blue
shifted-function legends. Articles use light body text on a dark background, with
orange headings and blue links. Search, navigation, tables, code, and the footer
share the same palette. The layout adapts to small screens and provides visible
keyboard focus, reduced-motion support, and a light print treatment.

The stylesheet remains `docs/stylesheets/manual.css` so existing pages keep their
formatting. It uses system fonts without remote font requests. The calculator
mark in `docs/images/blog32.svg` is used for the header and favicon. The homepage's
two keys link to **Hardware Tags** and **Categories**, keeping the orange and
blue legends and bevelled button design. The header repository link uses
`https://github.com/jacober-calc/jacober-calc.github.io`; `repo_name` in
`zensical.toml` labels it as **jacober-calc**.

Use ordinary Markdown headings (`#`, `##`, `###`). Add section numbers to the
heading text yourself only when an article needs them. For inline notation:

| Meaning | Markdown / HTML |
| --- | --- |
| Physical key | `**XEQ**{.button}` |
| Key with a special character | `**√x**{.button}` or `**Σ+**{.button}` |
| Orange shifted function | `**GTO**{.or}` |
| Blue shifted function | `**EQN**{.bl}` |
| Calculator display / soft-menu text | `<kbd>RAD</kbd>` |
| Letter selection | `[Q]` |
| File path or program source | ordinary backticks / fenced code blocks |

For example, `2 **ENTER**{.button} 3 **+**{.button}` uses plain digits and black key
labels. This syntax accepts literal plus signs without escaping. Function labels
can use normal Unicode: √x, eˣ, yˣ, Σ+, π, ×, ÷, ▲, ▼, ≤, ≥, and ≠. For compound
labels, inline HTML such as `<sup>` and `<sub>` is also available.

When a shift key itself needs to appear as a blank coloured rectangle, use:

```html
<span class="ors" role="img" aria-label="Orange shift">&nbsp;</span>
<span class="bls" role="img" aria-label="Blue shift">&nbsp;</span>
```

The attribute syntax uses Zensical's existing `attr_list` support. No additional
packages, fonts, scripts, or remote stylesheet services are needed.

## GitHub Pages

In the repository's **Settings > Pages**, set **Source** to **GitHub Actions**.
Once the workflow has been pushed to GitHub, pushes to `main` will build and
publish the website. Setup alone does not publish anything.

## Drafts and publishing

Use `backstage` for ongoing changes. Commit and push there to save work on GitHub;
those pushes do not update the public website. Preview locally with `./site.sh serve`.
When ready, open a pull request from `backstage` into `main` and merge it. That merge
triggers the website deployment. Manual deployments also run only from `main`.

To require pull requests for `main`, go to **Settings > Rules > Rulesets**, use the
**New ruleset** menu to **Import a ruleset**, and select
`.github/main-ruleset.json` from this checkout. Confirm **Active** enforcement and
save it. The file requires pull requests, blocks force pushes and deletion, and
has no bypass actors. It requires zero review approvals so a solo maintainer can
merge their own pull requests. Committing the JSON file does not activate it;
it must be imported in GitHub.

## License

MIT; see [LICENSE](LICENSE).
