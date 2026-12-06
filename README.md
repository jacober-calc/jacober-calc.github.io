# Notes from the Stack

A standard MkDocs document site at <https://jacober-calc.github.io/> using
Material for MkDocs with its dark Slate palette. MkDocs creates navigation
automatically from the Markdown files in `docs/`, with the homepage first and
other documents sorted by filename.

## Files

```text
docs/index.md       Homepage
docs/               Markdown documents, images, and downloads
mkdocs.yml          Site settings
requirements.txt    MkDocs and theme versions
```

## Clone and write

```sh
git clone https://github.com/jacober-calc/jacober-calc.github.io.git
cd jacober-calc.github.io
```

Create a Markdown document directly in `docs/`, or use subfolders to group
related documents. For example, `docs/calculator-notes.md`:

```markdown
# Calculator notes

Write an introduction here.

## A heading

Use **bold**, *italic*, lists, tables, links, and fenced code blocks.
```

The first `#` heading supplies the document title. Link between documents with
relative Markdown links such as `[Calculator notes](calculator-notes.md)`.
Keep images alongside the documents and link them with paths such as
`![Display](display.jpg)`.

## Publish from your terminal

```sh
git pull --ff-only
nano docs/calculator-notes.md
git add docs/
git commit -m "Add calculator notes"
git push origin main
```

GitHub builds and publishes pushes to `main`. Posting from another computer
only needs Git, a text editor, and your GitHub authentication. Check
**Actions > Publish site** for the result.

In **Settings > Pages**, set **Source** to **GitHub Actions**. The workflow is
in `.github/workflows/publish.yml`; generated HTML is ignored by Git.

## Optional local preview

With Python 3.11 or newer installed:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Open <http://127.0.0.1:8000/> in your browser or with
`links http://127.0.0.1:8000/`.

Use `python -m mkdocs build --strict` to check the site before pushing.
