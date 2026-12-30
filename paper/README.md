LaTeX source for the paper. Read the compiled version in [main.pdf](main.pdf).

## Build

Requires TeX Live 2023 or later. On Ubuntu 24.04:

```sh
sudo apt install latexmk texlive-latex-extra texlive-bibtex-extra texlive-fonts-recommended lmodern
```

Then, from this folder:

```sh
latexmk -pdf main.tex
```

Without `latexmk`:

```sh
pdflatex main && bibtex main && bibtex further && pdflatex main && pdflatex main
```
