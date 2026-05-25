---
name: empirical-finance-latex
description: House style for writing empirical finance, entrepreneurial finance, and blockchain/crypto research papers in LaTeX. Use this skill whenever the user is drafting, formatting, or restructuring an academic working paper or journal submission in economics/finance — especially when building regression tables, summary-statistics tables, correlation matrices, multi-panel tables, machine-learning/SHAP tables, figure exhibits, hypothesis blocks, variable-definition appendices, or when they ask for "a results table", "summary statistics", "the exhibits", or want output matching their existing paper style. Apply it for any .tex file that looks like an empirical finance manuscript, and reach for it even when the user only says "make me a table like in my paper" or "format these results" without naming LaTeX explicitly.
---

# Empirical Finance Paper LaTeX House Style

This skill encodes a specific, battle-tested house style for empirical finance / entrepreneurial finance / blockchain research papers. It is derived from two complete manuscripts (an AI-and-crowdfunding paper and an Ethereum-cybercrime paper) that share one consistent visual and structural grammar. The goal is to reproduce that grammar exactly so new sections, tables, and figures drop into an existing manuscript without looking foreign.

The defining characteristics of this style: `booktabs`-only rules (never `\hline` inside the table body except in a few legacy variable-definition tables), coefficient-over-standard-error stacking with starred significance, panel headers via `\multicolumn`, fixed-effects checkmark blocks, a `minipage` notes block beneath every exhibit, `[Place Table X about here]` placeholders in the body with all floats collected at the end, and double-spaced prose with single-spaced tables and references.

## When you are doing what

- **Writing a new table** → read `references/tables.md`. It has copy-paste skeletons for every table type in the corpus (summary stats, group comparison, correlation matrix, main regression, disaggregated-components, model-comparison, ML-performance, SHAP, congruence/subsample, taxonomy, variable definitions).
- **Adding a figure / exhibit** → read `references/figures.md` for the binned-scatter, subfigure-grid, and event-study-plot patterns plus the placeholder convention.
- **Setting up or matching the document scaffold** (preamble, abstract, sectioning, hypotheses, appendix renumbering) → read `references/document-structure.md`.
- **Quick reminders on the shared micro-conventions** (significance stars, number formatting, spacing, citation commands) → the "Core conventions" section below is usually enough; the reference files repeat the details in context.

Always read the relevant reference file before writing more than a few lines — the skeletons encode column-spec details (`@{\extracolsep{...}}`, `\cmidrule(lr)` spans, `arydshln` dashes) that are tedious to reconstruct from memory and easy to get subtly wrong.

## Core conventions (the non-negotiable shared grammar)

### Significance markers
Significance is shown with custom commands `\tstar` (***), `\dstar` (**), `\ostar` (*) defined in `preamble.sty`, appended directly to a coefficient: `0.316\tstar`. The notes line always reads `*** p<0.01, ** p<0.05, * p<0.10.` (sometimes written `p$<$0.01`). When `preamble.sty` is unavailable, fall back to literal superscripts `$^{***}$` but flag this to the user — matching their existing macro is preferred.

### Coefficients and standard errors
Regression cells stack the coefficient on one row and the standard error in parentheses on the row directly beneath it:
```latex
AI recommendation & 0.316\tstar & 0.293\tstar \\
   & (0.054) & (0.054) \\
```
Standard errors are "in parentheses" by default; the notes line states whether they are robust. Negative numbers use an en-dash in body text discussions but a literal `-` or `$-$` in cells (the corpus uses `$-$` in correlation/summary tables, plain `-` in some regression tables — match the surrounding table).

### Number formatting
Two or three decimals for coefficients, R-squared reported as a decimal (0.229) in regression tables but sometimes in percentage points ("in pp") in comparison tables. Dollar amounts: `\$11.26 million`, `\$1.65 billion`, log values to two decimals. Counts use thousands separators with commas (`1,407`, `200,865`). Percentages computed in-text show the formula, e.g. `37.2\% ($=$(exp(0.316))$-$1 $\times$ 100\%)`.

### Spacing
Body is `\doublespacing` (set after the abstract). Tables, references, and variable-definition longtables are `\singlespacing` or wrapped in `\begin{spacing}{1}`. Use `\addlinespace` between conceptual blocks of rows inside `booktabs` tables (not `\\[3pt]`), and `\addlinespace[3pt]` only where the corpus does (the cybercrime DiD tables).

### Rules and structure inside tables
Use `\toprule`, `\midrule`, `\bottomrule` from `booktabs`. Group rows under italic underlined sub-headers spanning all columns:
```latex
\multicolumn{6}{l}{\textit{\underline{Controls: startup characteristics}}}\\
```
Panel headers are centered bold across all columns:
```latex
\multicolumn{12}{c}{\textbf{\textit{Panel A: Total Risk}}}\\
```
Dashed horizontal separators (for panels or after a coefficient block) use `arydshln`'s `\hdashline[0.3pt/2pt]`.

### Fixed-effects / controls block
Near the bottom of every regression table, before the R-squared rows, list controls and fixed effects with a checkmark in every model column:
```latex
\midrule
Control variables & \checkmark & \checkmark & \checkmark \\
Quarter-year fixed effects & \checkmark & \checkmark & \checkmark \\
Country fixed effects & \checkmark & \checkmark & \checkmark \\
\midrule
R-squared & 0.229 & 0.236 & 0.238 \\
Adj. R-squared & 0.187 & 0.193 & 0.194 \\
Observations & 1,076 & 1,076 & 1,076 \\
```
(In the cybercrime paper checkmarks use `\cmark`/`\xmark` and "Yes/No"; in the AI paper they use `\checkmark`. Match the file you are editing.)

### Notes block
Every table and figure ends with a notes block. For tables, a `minipage` of `\textwidth` immediately after `\end{tabular}`:
```latex
\begin{minipage}{\textwidth}
\vspace{0.5em}
\footnotesize
\textit{Notes:} Standard errors in parentheses. *** p<0.01, ** p<0.05, * p<0.10.
... explain specifications, what each column is, FE, sample ...
\end{minipage}
```
For `longtable` and `threeparttable` the notes go in `\begin{tablenotes}` or a trailing `\singlespacing{\small{\noindent\textbf{Note:} ...}}` block — match the table's framework. Notes always: (i) state SE type and significance thresholds, (ii) decode every column/panel, (iii) name the controls/FE (often "the same control variables and fixed effects as in Table~\ref{tab:...}"), (iv) give variable-definition pointer to the appendix.

### Float placement
Do **not** inline tables and figures where they are discussed. Instead drop a centered placeholder in the prose:
```latex
\bigskip
\centerline{\textbf{[Place Table~\ref{tab:...} about here]}}
\bigskip
```
(The cybercrime paper uses `\centerline{\bf [Place Table~\ref{...} about here.]}`.) Then collect all floats in an "Exhibits" section after the references, each on its own `\clearpage`. Wide tables go in `landscape` (from `lscape`/`pdflscape`) or as a `sidewaystable`.

### Citations
`biblatex` style: `\parencite{key}` for parenthetical, `\textcite{key}` for in-text author-as-subject, `\cite{key}` inside an already-parenthetical list. References printed with `\printbibliography`. Never hand-format a citation.

## Reference files

- `references/tables.md` — skeletons for all 11 table archetypes. **Read this for any table work.**
- `references/figures.md` — figure/exhibit patterns and the placeholder convention.
- `references/document-structure.md` — preamble, abstract, sectioning, hypothesis blocks, executive summary, appendix renumbering.

## A note on faithfulness

The two source papers are not perfectly identical (one uses `\checkmark`, the other `\cmark`; one stacks panels with `\multicolumn{N}{c}`, the other occasionally differs). When extending an existing file, **always match that file's local choices** over the "canonical" version in the references. The references give you a correct starting point; the surrounding manuscript is the source of truth for micro-decisions. When starting fresh, default to the AI-paper conventions (they are the cleaner, more recent set) unless the user says otherwise.
