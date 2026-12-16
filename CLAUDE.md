# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

Personal documents repository. Currently contains a CV (`cv/`) built with LaTeX on the [Awesome-CV](https://github.com/posquit0/Awesome-CV) template (`awesome-cv.cls`, CC BY-SA 4.0).

## Build

The CV has two variants, each with its own entry point. Compile from inside `cv/` (the `.tex` files use paths relative to that directory):

```bash
cd cv && make                      # both variants
cd cv && lualatex cv.tex           # Software Engineer variant -> cv.pdf
cd cv && lualatex cv-architect.tex # Software Architect variant -> cv-architect.pdf
```

The last successful build used LuaLaTeX (TeX Live 2026). XeLaTeX also works — the class only requires a fontspec-capable engine; plain `pdflatex` will not work. `*.aux` and `*.log` are build artifacts.

## Structure

- `cv/cv.tex`, `cv/cv-architect.tex` — variant entry points. Each only defines `\cvvariant` (the override folder name) and `\cvposition` (the header title), then inputs `base.tex`.
- `cv/base.tex` — the shared document: config (colors, margins, personal info in the header) and the ordered list of `\cvpart{...}` sections. Not compiled directly. To add/remove/reorder sections for both variants, edit the `\cvpart` list at the bottom.
- `cv/lib/*.tex` — one file per CV section (education, skills, experience, etc.). These are the shared defaults and are exactly what the Software Engineer variant uses.
- `cv/architect/*.tex` — overrides for the Software Architect variant. `\cvpart{name}` loads `architect/name.tex` if it exists and falls back to `lib/name.tex`. Currently overridden: `summary`, `experience` (same bullets as `lib/`, ordered design-first). A fact that changes in an overridden section (dates, titles, a new role) must be changed in both files.
- `cv/awesome-cv.cls` — the template class. Prefer configuring via the hooks exposed in `cv.tex` (e.g. `\colorlet{awesome}{...}`, `\setbool{acvSectionColorHighlight}`) over editing the class directly. Local patches (re-apply if the class is ever updated from upstream): (1) a `%` after `\end{minipage}` in `\makecvheader` (line ~534) fixes a persistent 1.46pt overfull hbox caused by the newline between the photo and text minipages; (2) the `\faAlt` alt-text for mobile and email in `\makecvheader` is `\@mobile`/`\@email` instead of `tel:\@mobile`/`mailto:\@email`, so PDF text extraction returns the plain number/address without URI schemes (the schemes remain in the `\href` targets).
