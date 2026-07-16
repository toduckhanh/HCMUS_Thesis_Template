# HCMUS Thesis Template

Production-oriented XeLaTeX template for undergraduate theses at University of
Science, Vietnam National University Ho Chi Minh City (HCMUS).

## Requirements

- XeLaTeX
- latexmk
- BibTeX
- Times New Roman installed on the system
- Perl available on `PATH` for MiKTeX latexmk on Windows

## Build

```powershell
latexmk
```

The compiled PDF is written to `build/main.pdf`.

To remove generated files:

```powershell
latexmk -C
```

## Project Structure

```text
HCMUS_Thesis_Template/
├── thesis.cls
├── main.tex
├── style.tex
├── commands.tex
├── cover.tex
├── frontmatter/
├── chapters/
├── bibliography/
├── figures/
├── logo/
├── latexmkrc
├── README.md
├── LICENSE
└── .gitignore
```

## Editing Metadata

Edit thesis metadata only in the `\ThesisSetup{...}` block in `main.tex`.
Template files read metadata through public commands provided by `thesis.cls`.

## Architecture

- `thesis.cls`: XeLaTeX enforcement, Times New Roman, math font, metadata API.
- `style.tex`: page geometry, headings, captions, headers, natbib, hyperref.
- `commands.tex`: public helper commands for thesis content.
- `cover.tex`: HCMUS-style blue/gold hard-cover page.
- `frontmatter/`: sub-cover, declaration, acknowledgements, abstracts, lists.
- `chapters/`: modular chapter templates.
- `bibliography/references.bib`: BibTeX database for natbib with `unsrtnat`.

The cover layout follows the public HCMUS/FIT CTDA thesis-format guidance.
