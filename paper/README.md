# Toward a Shared Definition of AI Memory

LaTeX source for the paper. Read the compiled version in [main.pdf](main.pdf).

| File | Contents |
| --- | --- |
| `main.tex` | Paper text |
| `references.bib` | Bibliography (BibTeX) |
| `main.pdf` | Compiled paper; rebuild it whenever the source changes |

## Build

Requires TeX Live 2023 or later. On Ubuntu 24.04:

```sh
sudo apt install latexmk texlive-latex-extra texlive-fonts-recommended lmodern
```

Then, from this folder:

```sh
latexmk -pdf main.tex
```

Without `latexmk`:

```sh
pdflatex main && bibtex main && pdflatex main && pdflatex main
```
