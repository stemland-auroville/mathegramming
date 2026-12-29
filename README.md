# Mathegramming

For children to learn Mathematics by visualising and making projects.

**Visual Math with programming and creativity. Book 1: The Book of Numbers**, by Dr. Sanjeev Ranganathan, C3STREAM Land Designs, Auroville ([c3streamland.com](https://c3streamland.com)).

The book uses the [Mathegramming App](https://mathegramming.web.app/), which is built on [Snap!](https://snap.berkeley.edu/), to explore numbers, with ideas from the history of mathematics in India. This repository holds its [Quarto](https://quarto.org/) source.

## Read it locally

Install [Quarto](https://quarto.org/docs/get-started/), then run:

```bash
quarto preview
```

To build the website into `_book/`:

```bash
quarto render
```

Only the HTML edition is set up. A PDF edition still needs a format entry in `_quarto.yml` and a font that supports Tamil.

## Deploy

The website is published with [GitHub Pages](https://pages.github.com/) from the `gh-pages` branch. A GitHub Actions workflow (`.github/workflows/publish.yml`) builds and publishes it on every push to `main`, except pushes that change only `README.md`. The published site is public.

```bash
git add -A
```

```bash
git commit -m "Update book"
```

```bash
git push origin main
```

Progress and errors are shown in the repository's **Actions** tab, where the **Publish book** workflow can also be run by hand.

To publish from your own computer instead:

```bash
quarto publish gh-pages
```

The site address is <https://stemland-auroville.github.io/mathegramming/>, unless the organisation uses a custom domain. If it does not appear after a few minutes, open the repository's **Settings → Pages** and set the source to the `gh-pages` branch, `/ (root)`. A private repository needs a paid GitHub plan for Pages.

## Contents

| Part | Chapters |
|---|---|
| | Dedication, Preface, Acknowledgements |
| Getting started | What, when, why, how; The Mathegramming App |
| Whole numbers | Number systems; The four operations; Squares, cubes and roots; Integers |
| Parts of a whole | Fractions; Divisibility, LCM and HCF; Decimals |
| Relationships | Rule of three, ratio, proportion; Percentage and simple interest |
| Beyond fractions | Surds |
| | Project index, Glossary, References |

## Files

| Path | What it holds |
|---|---|
| `_quarto.yml` | Book title, author and chapter order |
| `index.qmd` | Dedication and preface |
| `chapters/` | One file per chapter, plus the acknowledgements, project index, glossary and references |
| `images/` | Figures, in one folder per chapter |
| `scripts/` | The Snap! script behind each picture, in one folder per chapter |
| `library/` | The latest Snap! numbers library (`numbers.xml`), now v42. Its guide is the [online help](https://stemland-auroville.github.io/mathegrammingapp/) |
| `styles.css` | The Open button next to every script picture that links to the app |
| `references.bib` | Bibliography |

## Editing

- Edit the `.qmd` files directly. They are now the working source of the book.
- The original Word document belongs in `books/`, which git ignores.
- When there is a new version of the numbers library, replace `library/numbers.xml`, keep its name, and change the version number in the table above.
- The project index is a fixed list. Update `chapters/project-index.qmd` when you add, change or remove a project link.
- A project link with a QR code is written twice: a link for the web and a QR image for PDF. If the address changes, replace the QR image too.

## Status

- The text follows the author's wording.
- Figures do not yet have captions or alt text.
- External project links have not been tested.
