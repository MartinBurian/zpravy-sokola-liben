# Zprávy Sokola Libeň — instructions for agents

Quarterly newsletter of TJ Sokol Libeň, typeset in LaTeX (A5). One folder per
issue (`YY-N`, e.g. `26-4`), shared macros in `zpravy-commands.tex`.

**How to format articles and put together an issue: `FORMATTING.md`.**

## Build

XeLaTeX via latexmk (each issue has a `.latexmkrc`: `xelatex` → `xdvipdfmx`):

```bash
cd 26-4
latexmk zpravy-26-q4.tex
```

- After a failed build caused by a missing package, latexmk may not rebuild
  even once the package is installed (it thinks everything is up to date).
  Then use `latexmk -g`.
- Output: `zpravy-YY-qN.pdf`. The user renames it to `…-vK.pdf` themselves
  (or asks for it).
- Changes in `zpravy-commands.tex` affect **all** issues if they get rebuilt.
  Changes for a single issue only go into its main `.tex` preamble.

## Environment (Arch Linux container)

If TeX is missing, install it with pacman. `sudo` drops the proxy variables,
so they have to be passed through explicitly:

```bash
sudo --preserve-env=http_proxy,https_proxy,HTTP_PROXY,HTTPS_PROXY,no_proxy \
  pacman -S --noconfirm --needed \
  texlive-basic texlive-bin texlive-latex texlive-latexrecommended \
  texlive-latexextra texlive-xetex texlive-pictures texlive-langczechslovak \
  texlive-fontsrecommended texlive-binextra texlive-plaingeneric \
  poppler imagemagick ghostscript pandoc
```

- `texlive-plaingeneric` is needed for `ulem.sty`.
- `fmtutil` errors about `csplain` formats during installation don't matter
  (XeLaTeX doesn't use them).
- `poppler` (`pdfimages`, `pdftoppm`, `pdftotext`), `imagemagick` and
  `ghostscript` are used for checking and shrinking images (FORMATTING.md §9,
  §11).

**Sokol fonts** (`Sokol Tyrs`, `Sokol Fugner`) are in `fonts/`; fontconfig
needs to see them:

```bash
mkdir -p ~/.local/share/fonts && cp fonts/*.ttf ~/.local/share/fonts/ && fc-cache -f
fc-list | grep -i sokol
```

## Working with context

Articles, page renders and images are large. When formatting many articles or
reviewing the PDF visually, hand it to subagents with a precise brief and ask
them for a short report (not the contents of the files).
