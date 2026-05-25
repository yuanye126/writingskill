# Document Structure

The scaffold shared by both manuscripts: a custom-preamble article class, an unnumbered title-page abstract, double-spaced body, a specific section order, formatted hypothesis blocks, `[Place ... about here]` floats, an "Exhibits" section after references, and an appendix with `A.\arabic` renumbering.

## Preamble and class options

```latex
\documentclass[11pt,dvipsnames,svgnames,x11names,table]{article}
\usepackage{preamble}            % project-local style file (defines \tstar \dstar \ostar, etc.)
\usepackage{mathptmx}            % Times-like font (AI paper)
\usepackage{setspace, hyperref}
\singlespacing
% table/figure machinery actually used across the corpus:
\usepackage{caption}
\usepackage[flushleft]{threeparttable}
\usepackage{booktabs}
\usepackage{longtable}
\usepackage{multirow}
\usepackage{adjustbox}
\usepackage{subcaption}          % (cybercrime paper also loads subfig/subfigure — legacy)
\usepackage{arydshln}            % dashed \hdashline rules
\usepackage{float}
\usepackage{pdflscape}           % or lscape — landscape pages
\usepackage{amsthm}
\usepackage{ntheorem}
\newtheorem{hypo}{Hypothesis}
\overfullrule=0pt
```

The custom commands `\tstar` (***), `\dstar` (**), `\ostar` (*) and `\cmark`/`\xmark` live in `preamble.sty`. If that file is not present, define minimal fallbacks and tell the user — matching their existing `preamble.sty` is strongly preferred over redefining:
```latex
\providecommand{\tstar}{\textsuperscript{***}}
\providecommand{\dstar}{\textsuperscript{**}}
\providecommand{\ostar}{\textsuperscript{*}}
```

## Title and abstract

The title carries author affiliations and acknowledgments via `\thanks`. The abstract is a single justified paragraph followed by keywords and JEL codes, on an unnumbered page, with the page counter reset:
```latex
\maketitle
\begin{abstract}
\noindent <one dense paragraph stating contribution, method, headline results> 
  \bigskip
  \noindent\textit{\textbf{Keywords:}} ... \\
  \noindent\textit{\textbf{JEL Codes:}} C45, G24, G32, K22, L26\\
  \bigskip
\end{abstract}
\setcounter{page}{0}
\thispagestyle{empty}
\doublespacing      % body is double-spaced from here on
```

## Section order

The AI paper's order is the fullest template:
1. `\section{Executive summary}` (optional; a journal-style 2–3 paragraph précis)
2. `\section{Introduction}` — frictions/gap, research questions in a `quote`+`enumerate`, hypotheses previewed in bold, contributions, roadmap paragraph.
3. `\section{Theory and hypotheses}` — subsections each ending in a formatted hypothesis block.
4. `\section{Data}` — sample, variable definitions (dependent / independent / controls as `\subsubsection`s), summary statistics, correlation.
5. `\section{Results}` — one subsection per hypothesis, each opening with a figure reference and tightening to multivariate tables.
6. `\section{Discussion and concluding remarks}` — summary of findings, theoretical contributions & practical implications, limitations & future research, conclusion.

The cybercrime paper uses Introduction / Data and Empirical Predictions / Empirical Design / Results / Conclusion — a leaner variant. Match whichever the manuscript already uses.

## Research-question and hypothesis formatting

Research questions in the introduction:
```latex
\begin{quote}
\begin{enumerate}
    \item[i.] Does artificial outperform human intelligence in predicting capital formation; and
    \item[ii.] can AI serve as a device to correct human biases in investment decisions.
\end{enumerate}
\end{quote}
```

Hypotheses are stated as an indented italic line plus a parenthetical short-name label, set off with `\bigskip`:
```latex
\bigskip
\noindent\textit{\textbf{Hypothesis 1:} AI predicts investment outcomes of cryptocurrency token offerings.} \\(\textbf{\textit{Artificial Intelligence Hypothesis}}, henceforth ``\textit{\textbf{AIH}}'')
```
Sub-hypotheses use `2a`/`2b` labels. Once defined, the short bold-italic acronym (`\textbf{\textit{AIH}}`) is reused throughout. The cybercrime paper instead uses the `hypo` theorem environment:
```latex
\begin{hypo}
Victims of fraud become more risk-seeking after the event of fraud.
\end{hypo}
```

## References

Single-spaced, small font:
```latex
\clearpage
\singlespacing
\AtNextBibliography{\small}
\printbibliography[heading = bibintoc, title = {\LARGE References}]
```

## Exhibits and appendix

Floats are collected after the references under an Exhibits header, then the appendix renumbers tables/figures with an `A.` prefix:
```latex
\clearpage
\section*{\huge Exhibits}\label{sec:exhibits}
% ... all tables and figures, each on its own \clearpage ...

\clearpage
\section*{\huge Appendix}\label{sec:appendix}
\setcounter{table}{0}
\renewcommand{\thetable}{A.\arabic{table}}
% appendix tables (e.g., variable definitions) now numbered A.1, A.2, ...
```
For appendix figures add the parallel `\setcounter{figure}{0}` / `\renewcommand{\thefigure}{A.\arabic{figure}}`. An "Internet Appendix" (e.g., for the full AI prompt) uses `\renewcommand{\thetable}{IA.\arabic{table}}` and `verbatim` blocks for code/prompts.

## Cross-references and prose conventions

- Reference tables/figures with `\autoref{tab:...}` or `Table~\ref{tab:...}` and `Figure~\ref{fig:...}` (non-breaking tilde).
- When reporting an effect in prose, give both the coefficient/p-value and the economic magnitude with the transformation shown, e.g. "the recommendation is strongly significant ... a one unit increase ... increases the average funding amount of \$11.26 million by \$4.18 million, or 37.2\% ($=$(exp(0.316))$-$1 $\times$ 100\%)".
- Use `\textcite` when the author is the grammatical subject, `\parencite` otherwise; `\cite` inside an existing parenthetical list of references.
- Wrap large commented-out alternative tables/sections in `\begin{comment} ... \end{comment}` (from `verbatim`) rather than deleting — the corpus keeps retired specifications this way.
