# resume-template

ATS-friendly, single-page LaTeX resume ([resume.tex](resume.tex)).

## Build

- **Overleaf:** upload `resume.tex` and compile with the default pdfLaTeX compiler.
- **Local:** `latexmk -pdf resume.tex` (MiKTeX or TeX Live with the `XCharter` font package).

## ATS notes

- Single column with standard section headings, and no tables, icons, or images.
- `glyphtounicode` is enabled so parsers extract clean, searchable text.
- Links show their URLs as plain text, so parsers that ignore hyperlinks can still read them.
- Edit content with the `\role`, `\project`, and `\skill` helpers defined in the preamble.

