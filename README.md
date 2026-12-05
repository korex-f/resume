# Resume

My resume, written in LaTeX on [Jake's Resume](https://github.com/jakegut/resume) template (MIT).

**[View the latest PDF](https://korex-f.github.io/resume/IDRIS_IBRAHIM.pdf)**

Every push to `main` builds `main.tex` with `latexmk` and publishes `IDRIS_IBRAHIM.pdf` to the `gh-pages` branch. Past versions are kept in [`archive/`](archive/).

## Build locally

```sh
latexmk -pdf -outdir=_build main.tex
```
