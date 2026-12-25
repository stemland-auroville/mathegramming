# Mathegramming

For children to learn Mathematics by visualising and making projects.

**Mathematics with Visual Programming. Book 1: The Book of Numbers**, by Dr. Sanjeev Ranganathan, C3STREAM Land (formerly STEM Land), Auroville ([c3streamland.com](https://c3streamland.com)).

The book uses [Snap!](https://snap.berkeley.edu/) and [Polypad](https://polypad.amplify.com/) projects to explore numbers, with ideas from the history of mathematics in India. This repository holds its [Quarto](https://quarto.org/) source.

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

## Contents

| Part | Chapters |
|---|---|
| | Preface |
| Getting started | What, when, why, how; Snap! and modules |
| Whole numbers | Number systems; The four operations; Squares, cubes and roots; Integers |
| Parts of a whole | Fractions; Divisibility, LCM and GCD; Decimals |
| Relationships | Rule of three, ratio, proportion; Percentage and simple interest |
| Beyond fractions | Surds |
| | Project index, Glossary, References |

## Files

| Path | What it holds |
|---|---|
| `_quarto.yml` | Book title, author and chapter order |
| `index.qmd` | Preface |
| `chapters/` | One file per chapter, plus the project index and glossary |
| `images/` | Figures, in one folder per chapter |
| `references.bib` | Bibliography |
| `corrections.md` | Suggested fixes awaiting the author's approval |

## Editing

- Edit the `.qmd` files directly. They are now the working source of the book.
- The original Word document belongs in `books/`, which git ignores.
- The project index is a fixed list. Update `chapters/project-index.qmd` when you add, change or remove a project link.
- A project link with a QR code is written twice: a link for the web and a QR image for PDF. If the address changes, replace the QR image too.

## Status

- The text follows the author's wording. None of the fixes in [corrections.md](corrections.md) has been applied.
- Figures do not yet have captions or alt text.
- External project links have not been tested.
