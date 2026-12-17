---
name: tex-docs
description: Generate documents TeX-first — write the .tex source, then derive the PDF with tectonic or the DOCX with pandoc. Use whenever the user asks for a PDF, DOCX, resume/CV, study summary or any formatted document (files like ~/Downloads/*.tex).
source: original
---

# TeX-first documents

The source of truth is always a `.tex` file; PDF and DOCX are derived
artifacts. Never write a PDF or DOCX directly. Save the `.tex` where the
outputs go (usually `~/Downloads/<slug>.tex`): the user edits and versions
the TeX and recompiles without the agent.

## Pipeline

1. Write `<slug>.tex`.
2. **PDF**: `tectonic <slug>.tex` (tested with 0.15.0). The
   engine is XeTeX: `fontspec` works, and `[utf8]{inputenc}` /
   `[T1]{fontenc}` are harmless no-ops. Packages download on first use, so a
   first compile needs network and is slower; missing-package errors on a
   fresh machine are fixed by simply rerunning.
3. **DOCX**: `pandoc <slug>.tex -o <slug>.docx` (tested with 3.9). Pandoc does not know `tcolorbox`, `fontspec`, `titlesec` or
   custom macros like `\entry`: those environments are dropped or mangled.
   When DOCX is a target, write the TeX pandoc-friendly: plain
   `\section`/`\subsection`, `itemize`/`enumerate`, plain `tabular`,
   `\textbf`/`\emph`. If the same content needs both outputs, keep the
   pretty TeX for the PDF and a second pandoc-friendly TeX for the DOCX
   (same body, plain presentation).
4. Verify: tectonic exits nonzero on failure. For a one-pager (CV), confirm
   the PDF is 1 page (`pdfinfo <slug>.pdf` when present, else visually).

## Content conventions

- Content is pt-BR unless asked otherwise.
- Tight lists via enumitem: `\setlist[itemize]{topsep=1pt,itemsep=0pt,parsep=0pt}`.
- Compact vertical spacing (`\vspace` adjustments under section titles) is a
  recurring habit; keep paragraphs dense, no filler.

## Templates

### A. Study summary (prova/estudo, boxes)

Example file: `~/Downloads/resumo_p2.tex`
(custom `\newcommand` shortcuts per subject, centered title block).
Preamble skeleton:

```latex
\documentclass[10pt,a4paper]{article}
\usepackage[margin=2cm]{geometry}
\usepackage{amsmath,amssymb}
\usepackage{fontspec}
\usepackage{xcolor}
\usepackage{booktabs}
\usepackage{enumitem}
\usepackage{tcolorbox}
\tcbuselibrary{skins,breakable}

% caixa cinza: serve para / vantagens / cuidado
\newtcolorbox{infobox}[1][]{enhanced,breakable,
  colback=gray!12,colframe=gray!12,boxrule=0pt,arc=1mm,
  left=2mm,right=2mm,top=1mm,bottom=1mm,#1}

% fórmulas em caixa de borda fina
\newtcolorbox{formulabox}[1][]{enhanced,breakable,
  colback=white,colframe=black!60,boxrule=0.4pt,arc=1mm,
  left=2mm,right=2mm,top=1mm,bottom=1mm,#1}
\newtcolorbox{formulatitle}[1]{enhanced,breakable,
  colback=white,colframe=black!60,boxrule=0.4pt,arc=1mm,
  left=2mm,right=2mm,top=1mm,bottom=1mm,
  title={#1},fonttitle=\bfseries,colbacktitle=white,coltitle=black!80}

% exemplo com conta resolvida
\newtcolorbox{exemplobox}[1][]{enhanced,breakable,
  colback=gray!8,colframe=gray!50,boxrule=0.4pt,arc=1mm,
  title={Exemplo},fonttitle=\bfseries,colbacktitle=gray!20,coltitle=black,#1}

% pegadinha / dica de prova (tracejada)
\newtcolorbox{pegadinha}[1][]{enhanced,breakable,
  colback=white,colframe=black!70,boxrule=0.6pt,arc=1mm,
  borderline={0.6pt}{0mm}{black!70,dashed},
  title={Pegadinha / dica de prova},fonttitle=\bfseries,
  colbacktitle=white,coltitle=black,#1}

% questão provável (borda grossa)
\newtcolorbox{questao}[1]{enhanced,breakable,
  colback=white,colframe=black!80,boxrule=1pt,arc=1mm,
  title={Questão provável — #1},fonttitle=\bfseries,
  colbacktitle=black!85,coltitle=white}

\setlist[itemize]{topsep=1pt,itemsep=0pt,parsep=0pt}
\pagestyle{myheadings}
\markright{<Disciplina> --- Resumo para a prova <N>}
```

Define subject shortcuts as `\newcommand` (`\Remp` = `R_{\text{emp}}`) when
formulas repeat. Structure per topic: theory in `infobox`, formulas in
`formulabox`/`formulatitle`, worked example in `exemplobox`, exam trap in
`pegadinha`, expected question in `questao`.

### B. One-page CV

Example file: `~/Downloads/cv-1pag.tex`. Preamble skeleton:

```latex
\documentclass[10pt,a4paper]{article}
\usepackage[left=1.3cm,right=1.3cm,top=0.9cm,bottom=0.8cm]{geometry}
\usepackage{enumitem}
\usepackage{titlesec}
\usepackage{hyperref}
\usepackage{parskip}

\hypersetup{colorlinks=true,urlcolor=black,linkcolor=black,
  pdftitle={<Author> - Curriculo},pdfauthor={<Author>}}

\pagestyle{empty}

\titleformat{\section}{\large\bfseries}{}{0em}{}[\vspace{-0.6em}\rule{\textwidth}{0.6pt}]
\titlespacing{\section}{0pt}{0.45em}{0.15em}

\newcommand{\entry}[4]{%
  \noindent\textbf{#1}\hfill{#2}\\
  \textit{#3}\hfill\textit{#4}\vspace{0.05em}
}

\newenvironment{bullets}
  {\begin{itemize}[leftmargin=1.05em,itemsep=0.03em,parsep=0pt,topsep=0.15em,label=\textbullet]}
  {\end{itemize}}

\setlength{\parindent}{0pt}
\setlength{\parskip}{0pt}
```

Header is a centered block (name + city/phone/email + linkedin/github/site
with `$|$` separators). Sections: Resumo Profissional, Formação Acadêmica,
Experiência, Projetos, Habilidades — `\entry` for dated entries, `bullets`
for achievements. Must stay 1 page.
