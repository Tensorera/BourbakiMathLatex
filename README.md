# BourbakiMathLatex

This repository collects LaTeX editions of Nicolas Bourbaki’s mathematical works for reading, searching, compiling, and revising the texts.

## Repository layout

- [English LaTeX editions](<ConvertedLatex(EN)>)
- [Chinese LaTeX editions](<ConvertedLatex(CH)>)

The editions are organized by work and chapter. They cover theory of sets, algebra, general topology, functions of a real variable, topological vector spaces, integration, Lie groups and Lie algebras, commutative algebra, spectral theory, differential and analytic manifolds, algebraic topology, and the history of mathematics. A typical book directory contains the following files and folders.

- `main.tex` is the entry point for compilation.
- `chapters/` contains the LaTeX source by chapter.
- `images/` contains figures used in the text.
- `main.pdf` is the compiled preview.
- `build_manifest.json` or `translation_manifest.json` records the conversion or translation.

## Exercises and solutions

The [exercise collection](exercises/) contains 6,252 numbered exercises with solutions and notes in Chinese. Each exercise has its own Markdown file, organized by book, chapter, and section. The notes flag open questions, incomplete statements, and proof gaps where applicable. See the [exercise organization and naming conventions](exercises/AGENTS.md).

## Building the PDFs

Use XeLaTeX with a reasonably complete TeX Live installation. From the directory of the book you want to compile, run the following command.

```bash
latexmk -xelatex main.tex
```

You can also run `xelatex main.tex` several times to resolve the table of contents and cross-references. The Chinese editions require `ctex` and suitable Chinese and Latin fonts.

## Notes

This project is intended for personal study, research, and LaTeX editing. Automated conversions and translations may contain omissions or errors, so consult the original sources when accuracy matters. Copyright in the original works and related materials belongs to the respective rights holders. Use of those materials is subject to applicable law and the permissions granted by their rights holders.
