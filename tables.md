# Table Skeletons

Eleven table archetypes appear across the two manuscripts. Each skeleton below is ready to copy and adapt. Preserve the column specification, rule placement, sub-header style, FE/controls block, and notes block exactly — those are the load-bearing parts of the house style.

## Table of contents
1. [Summary statistics (`longtable`)](#1-summary-statistics)
2. [Group / subsample comparison with difference column](#2-group-comparison)
3. [Correlation matrix (landscape)](#3-correlation-matrix)
4. [Main regression with interaction columns](#4-main-regression)
5. [Disaggregated components (one regressor per column)](#5-disaggregated-components)
6. [Variance / model comparison (`@{\extracolsep}` + dashed lines)](#6-model-comparison)
7. [Machine-learning performance](#7-ml-performance)
8. [SHAP / explainable-AI ranking (`longtable`, multi-panel)](#8-shap)
9. [Subsample regression (congruence / optimism / heterogeneity)](#9-subsample)
10. [Taxonomy / descriptive long table (landscape `longtable`)](#10-taxonomy)
11. [Variable definitions (two-column `longtable`)](#11-variable-definitions)

Also see [multi-panel DiD tables](#multi-panel-did) at the end — the cybercrime paper's dense panel-stacked format.

---

## 1. Summary statistics
`longtable` so it can break across pages; conceptual blocks separated by italic-underlined spanning sub-headers and `\addlinespace`.

```latex
{\footnotesize
\begin{longtable}{lrrrrrrrr}
\caption{Summary statistics}
\footnotesize
\label{tab:descriptive_stats} \\
\toprule
& Mean & SD & Min & Q25 & Median & Q75 & Max & \# obs. \\
\midrule
\endfirsthead
\multicolumn{9}{c}{\textit{(continued from previous page)}} \\
\toprule & Mean & SD & Min & Q25 & Median & Q75 & Max & \# obs. \\
\midrule
\endhead
\addlinespace
\multicolumn{9}{l}{\textbf{\textit{Dependent variables: startup valuation}}}\\
\addlinespace
Funding amount, in \$ (log) & 15.09 & 1.95 & 0.11 & 14.08 & 15.42 & 16.49 & 18.54 & 1,407 \\
\addlinespace
\multicolumn{9}{l}{\textbf{\textit{Controls: startup characteristics}}}\\
\addlinespace
Team size, in \# FTEs & 11.42 & 7.14 & 1.00 & 6.00 & 10.00 & 15.75 & 35.00 & 2,750 \\
\bottomrule
\end{longtable}}
```
Notes (if needed) go in a trailing `\singlespacing{\small{\noindent\textbf{Note:} ...}}` block after `\end{longtable}`.

---

## 2. Group comparison
Two stacked column groups (weak vs. strong, victim vs. control) joined by `\cmidrule(lr)`, plus a final difference column carrying significance stars and a parenthetical p-value. The `\hfill` trick right-aligns the p-value inside the cell.

```latex
\begin{table}[H]
\centering
\caption{Summary statistics for strong vs. weak AI investment recommendations}
\label{tab:group_comparison}
\footnotesize
\begin{tabular}{l*{6}{r}r}
\toprule
\multirow{2}{*}{} & \multicolumn{3}{c}{AI agent: \textbf{weak}} & \multicolumn{3}{c}{AI agent: \textbf{strong}} & \\
\cmidrule(lr){2-4} \cmidrule(lr){5-7}
 & Mean & SD & \# obs. & Mean & SD & \# obs. & $\Delta$ s$-$w (p-value) \\
\midrule
\addlinespace
\multicolumn{8}{l}{\textbf{\textit{Dependent variables}}}\\
\addlinespace
Funding amount, in \$ (log) & 14.48 & 2.16 & 513 & 15.48 & 1.70 & 833 & 0.99$^{\small\tstar}$\hfill (0.00) \\
\bottomrule
\end{tabular}
\begin{minipage}{\textwidth}
\vspace{0.5em}
\footnotesize
\textit{Notes:} Weak and strong recommendations are split at the 50th percentile.
*** p<0.01, ** p<0.05, * p<0.10.
\end{minipage}
\end{table}
```

---

## 3. Correlation matrix
Lower-triangular, in `landscape`, `\scriptsize`, with `1.000` on the diagonal and stars on the off-diagonal entries.

```latex
\begin{landscape}
\begin{table}[htbp]
\centering
\caption{Correlation matrix}
\label{tab:correlation_matrix}
\scriptsize
\begin{tabular}{l*{14}{c}}
\toprule
Variable & (1) & (2) & (3) & (4) & (5) & (6) & (7) & (8) & (9) & (10) & (11) & (12) & (13) & (14) \\
\midrule
\addlinespace
\multicolumn{15}{l}{\textbf{\textit{Dependent variable}}}\\
\addlinespace
(1) Funding amount, in \$ log & 1.000 &  &  &  &  &  &  &  &  &  &  &  &  &  \\
(2) Rating by AI & 0.313\tstar & 1.000 &  &  &  &  &  &  &  &  &  &  &  &  \\
(3) Rating by human experts & 0.063 & 0.179\tstar & 1.000 &  &  &  &  &  &  &  &  &  &  &  \\
\bottomrule
\end{tabular}
\end{table}
\end{landscape}
```

---

## 4. Main regression
The workhorse table. Spanning model-group headers, italic-underlined row-group sub-headers, coefficient-over-SE stacking, the FE/controls checkmark block, then R-squared / Adj. R-squared / Observations, then a `\textwidth` `minipage` notes block decoding every column.

```latex
\begin{table}[htbp]
\centering
\caption{AI, Human Expert, and Human-Built Model Recommendations and Funding Performance}
\label{tab:ai_main_effects}
\scriptsize
\begin{tabular}{l*{7}{c}}
\toprule
& \multicolumn{1}{c}{\textbf{AI}} & \multicolumn{2}{c}{\textbf{AI * Human}} & \multicolumn{2}{c}{\textbf{AI * Human-built linear model}} \\
\midrule
\multicolumn{6}{l}{\textit{\underline{Key variables}}}\\
\addlinespace
AI recommendation & 0.316\tstar & 0.293\tstar & 0.657\dstar & 0.313\tstar & 0.556\dstar \\
   & (0.054) & (0.054) & (0.263) & (0.054) & (0.265) \\
Rating by human experts &  & 0.173\tstar & 0.500\dstar &  &  \\
   &  & (0.057) & (0.238) &  &  \\
AI $\times$ Rating by human experts &  &  & -0.055 &  &  \\
   &  &  & (0.039) &  &  \\
\addlinespace
\multicolumn{6}{l}{\textit{\underline{Controls: startup characteristics}}}\\
\addlinespace
Team size, in \# FTEs & 0.036\tstar & 0.030\tstar & 0.030\tstar & 0.035\tstar & 0.035\tstar \\
   & (0.008) & (0.008) & (0.008) & (0.008) & (0.008) \\
\addlinespace
\multicolumn{6}{l}{\textit{\underline{Controls: market characteristics}}}\\
\addlinespace
Bull Market & 1.220\tstar & 1.233\tstar & 1.118\tstar & 1.219\tstar & 1.139\tstar \\
   & (0.304) & (0.303) & (0.313) & (0.304) & (0.316) \\
\midrule
Control variables & \checkmark & \checkmark & \checkmark & \checkmark & \checkmark \\
Quarter-year fixed effects & \checkmark & \checkmark & \checkmark & \checkmark & \checkmark \\
Country fixed effects & \checkmark & \checkmark & \checkmark & \checkmark & \checkmark \\
\midrule
R-squared & 0.229 & 0.236 & 0.238 & 0.230 & 0.230 \\
Adj. R-squared & 0.187 & 0.193 & 0.194 & 0.187 & 0.187 \\
Observations & 1,076 & 1,076 & 1,076 & 1,076 & 1,076 \\
\bottomrule
\end{tabular}
\begin{minipage}{\textwidth}
\vspace{0.5em}
\scriptsize
\textit{Notes:} Standard errors in parentheses. *** p$<$0.01, ** p$<$0.05, * p$<$0.10.
All models include quarter-year fixed effects and top-30 country dummies.
The dependent variable is the Funding amount in \$ (log) across all specifications.
Column (1) is the baseline; columns (2)--(3) add human-expert interactions;
columns (4)--(5) the human-built-model interactions.
\end{minipage}
\end{table}
```

---

## 5. Disaggregated components
One key regressor per column (because including all simultaneously is infeasible from multicollinearity — say so in a footnote). Same skeleton as the main regression but each key row is populated in exactly one column.

```latex
\begin{tabular}{l*{5}{c}}
\toprule
\multicolumn{6}{c}{\textit{Dependent variable:} Funding amount, in \$ (log)} \\
\midrule
\multicolumn{6}{l}{\underline{\textit{AI investment recommendation: evaluation dimensions}}}\\
\addlinespace
\quad Market Opportunity & 0.176\tstar &  &  &  &  \\
   & (0.038) &  &  &  &  \\
\quad Technical Innovation &  & 0.144\tstar &  &  &  \\
   &  & (0.037) &  &  &  \\
\quad Problem-Solution Fit &  &  & 0.157\tstar &  &  \\
   &  &  & (0.051) &  &  \\
% ... continue one dimension per column ...
\bottomrule
\end{tabular}
```

---

## 6. Model comparison
Uses `@{\extracolsep{30pt}}` for generous inter-column spacing and `\hdashline`-style dashed rows (via `\hdashline` from `arydshln`, or the corpus's `\hdashline`/`\addlinespace` mix) to separate the metric block from the improvement block. Improvement rows span the data columns with `\multicolumn`.

```latex
\begin{table}[H]
\centering
\caption{Variation explained by humans vs. human-built models vs. AI}
\label{tab:model_comparison}
\scriptsize
\begin{tabular}{@{\extracolsep{30pt}} lccc}
\toprule
 & \multicolumn{3}{c}{Funding amount, in \$ (log)} \\
\cmidrule(lr){2-4}
 & Human & Human-built model & AI \\
\midrule
R-squared, in pp & 19.75 & 18.26 & 22.93 \\
Adj. R-squared, in pp & 15.43 & 13.87 & 18.69 \\
\addlinespace
\hdashline
\addlinespace
AI improvement over human in R-squared & \multicolumn{3}{c}{3.18 pp = 16.09\%} \\
\addlinespace
AI improvement over human-built model in R-squared & \multicolumn{3}{c}{4.66 pp = 25.54\%} \\
\bottomrule
\end{tabular}
\begin{minipage}{\textwidth}
\vspace{0.5em}
\footnotesize
\textit{Notes:} Goodness-of-fit for models predicting funding amounts. All R-squared values in
percentage points (pp); improvements show absolute (pp) and relative (\%) gains.
\end{minipage}
\end{table}
```

---

## 7. ML performance
Grouped metric headers (R-squared / RMSE / MAE) each spanning Train and Test via `\cmidrule(lr)`, plus a CV-score column with `mean±SD` and a rank column. Long methodological notes go in the `minipage` (hyperparameter grids, split ratio, seed).

```latex
\begin{table}[htbp]
\centering
\caption{A machine-learning approach to predicting capital formation}
\label{tab:ml_performance}
\footnotesize
\begin{tabular}{l*{9}{c}}
\toprule
\multirow{2}{*}{Outcome} & \multirow{2}{*}{Model} & \multicolumn{2}{c}{R-squared} & \multicolumn{2}{c}{RMSE} & \multicolumn{2}{c}{MAE} & CV Score & Rank \\
\cmidrule(lr){3-4} \cmidrule(lr){5-6} \cmidrule(lr){7-8}
 & & Train & Test & Train & Test & Train & Test & Mean±SD & \\
\midrule
\multirow{2}{*}{Funding amount} & Random Forest & 0.3050 & 0.1683 & 1.5320 & 1.8735 & 1.1816 & 1.3857 & 0.111±0.061 & 1 \\
 & XGBoost & 0.2251 & 0.1566 & 1.6176 & 1.8866 & 1.2511 & 1.3871 & 0.111±0.069 & 2 \\
\bottomrule
\end{tabular}
\begin{minipage}{\textwidth}
\vspace{0.5em}
\footnotesize
\textit{Notes:} Out-of-sample metrics. 70/30 stratified split (seed = 42); 5-fold cross-validated
grid search. Search spaces and regularization detailed here. Lower RMSE/MAE is better.
\end{minipage}
\end{table}
```

---

## 8. SHAP
A multi-panel `longtable` (Panels A–D) ranking features by normalized Shapley value across models, with a `$\Delta$ to AI (\%)` column in the lead panel and explicit `Rank \#k:` prefixes in the all-features panel.

```latex
\begin{longtable}{@{}lrrr@{}}
\caption{Explainable AI: Normalized Shapley values for feature importance}
\label{tab:real_shap_comparison} \\
\toprule
\endfirsthead
\multicolumn{3}{c}{\textit{(continued from previous page)}} \\
\toprule
Feature & \multicolumn{1}{c}{Random Forest} & \multicolumn{1}{c}{XGBoost} \\
\midrule
\endhead
\multicolumn{4}{c}{\textbf{Panel A: Individual recommendations (from Random Forest)}} \\
\midrule
Recommendation type & \multicolumn{1}{c}{SHAP value} & \multicolumn{1}{c}{$\Delta$ to AI (\%)} \\
\cmidrule(lr){1-1} \cmidrule(lr){2-3}
AI recommendation & 0.230 &  &  \\
Human recommendation & 0.106 & $-$53.9 \\
\addlinespace
\midrule
\addlinespace
\multicolumn{4}{c}{\textbf{Panel D: All features across models}} \\
\midrule
Feature & \multicolumn{1}{c}{Random Forest} & \multicolumn{1}{c}{XGBoost} & \\
\cmidrule(lr){2-3}
Rank \#1: AI recommendation & 0.227 & 0.175 & \\
Rank \#2: Team size (FTEs) & 0.201 & 0.150 & \\
\bottomrule
\end{longtable}
\begin{minipage}{\textwidth}
\vspace{0.5em}
\footnotesize
\textit{Notes:} Mean absolute SHAP values for predicting funding amount. Higher values indicate
greater predictive importance.
\end{minipage}
```

---

## 9. Subsample
Two analysis blocks (e.g., AI-vs-humans and AI-vs-model) each split into two subsample columns, joined by `\cmidrule(lr)`, with two-line column headers. `@{\extracolsep{5pt}}` and `\tiny`/`\scriptsize` for density.

```latex
\begin{table}[!htb]
\centering
\caption{AI-human advice congruence and capital formation}
\label{tab:congruence}
\tiny
\begin{tabular}{@{\extracolsep{5pt}} lcccc}
\toprule
\multicolumn{5}{c}{\textit{Dependent variable:} Funding amount, in \$ million} \\
\midrule
 & \multicolumn{2}{c}{\textbf{AI and Humans}} & \multicolumn{2}{c}{\textbf{AI and Human-Built Model}} \\
\cmidrule(lr){2-3} \cmidrule(lr){4-5}
 & Strong advice & Moderate advice & Strong advice & Moderate advice \\
 & congruence & congruence & congruence & congruence \\
\midrule
\addlinespace
AI recommendation & 0.395\dstar & 0.429\tstar & 0.649\tstar & 0.248\dstar \\
  & (0.192) & (0.136) & (0.198) & (0.118) \\
Human recommendation & $-$0.003 & 0.064 &  &  \\
  & (0.166) & (0.135) &  &  \\
\addlinespace
Control variables & \checkmark & \checkmark & \checkmark & \checkmark \\
Time fixed effects (quarter) & \checkmark & \checkmark & \checkmark & \checkmark \\
Country fixed effects & \checkmark & \checkmark & \checkmark & \checkmark \\
\addlinespace
R-squared & 0.269 & 0.305 & 0.262 & 0.304 \\
Adj. R-squared & 0.175 & 0.169 & 0.155 & 0.178 \\
Observations & 466 & 325 & 418 & 353 \\
\bottomrule
\end{tabular}
\begin{minipage}{\textwidth}
\vspace{0.5em}
\footnotesize
\textit{Notes:} Standard errors in parentheses. *** p<0.01, ** p<0.05, * p<0.10.
Subsamples by congruence level. All specifications include the same controls and fixed effects
as in Table~\ref{tab:ai_main_effects}.
\end{minipage}
\end{table}
```

---

## 10. Taxonomy
A wide descriptive `longtable` in `landscape` with a wide `p{}` description column, right-aligned count columns, a `Total` row, and `\onehalfspacing` + `\renewcommand{\arraystretch}{1.3}` for breathing room.

```latex
\begin{landscape}
\onehalfspacing
{\renewcommand{\arraystretch}{1.3} \footnotesize
\begin{longtable}{p{0.25\textwidth}p{0.70\textwidth}rrr}
\caption{\textbf{A taxonomy of cybercrime on Ethereum}}
\label{tab:taxonomy}
\endfirsthead
\endhead
\toprule
Scam category & Description & \# addresses & \# transactions & \$ received \\
\midrule
Ponzi Scheme & A type of investment fraud ... & 124 & 1,539,927 & 989,408,032 \\
Giveaway & A scammer poses as a major company ... & 1,914 & 18,814 & 297,119,907 \\
\midrule
Total & & 5,644 & 1,783,981 & 1,651,407,924 \\
\bottomrule
\end{longtable}
\singlespacing{\small{\noindent\textbf{Note:} This table presents the cybercrime categories ...}}
\end{landscape}
```

---

## 11. Variable definitions
A two-column `longtable` (`p{4.2cm} p{11.6cm}`) wrapped in `\begin{spacing}{1}`, `\scriptsize`, with spanning italic-bold section dividers between `\midrule`s. This is the one place the corpus sometimes uses `\hline` instead of `booktabs` rules — match the file. Renumbered as `A.\arabic{table}` in the appendix (see `document-structure.md`).

```latex
\begin{spacing}{1}
\scriptsize
\begin{longtable}{p{4.2cm} p{11.6cm}}
\caption{Variable definitions} \label{tab:vardef} \\
\toprule
\emph{\textbf{Variable}} & \emph{\textbf{Definition}} \\
\midrule
\endfirsthead
\multicolumn{2}{c}{\tablename\ \thetable\ --- \textit{Continued from previous page}} \\
\toprule
\emph{\textbf{Variable}} & \emph{\textbf{Definition}} \\
\midrule
\endhead
\midrule
\multicolumn{2}{r}{\textit{Continued on next page}} \\
\endfoot
\bottomrule
\endlastfoot
\multicolumn{2}{c}{\emph{\textbf{Dependent variables}}} \\
\midrule
\addlinespace
Funding amount (\$ million) & ICO firm valuation measured as total amount raised (in million \$).\\
\addlinespace
\midrule
\multicolumn{2}{c}{\emph{\textbf{Controls: startup characteristics}}} \\
\midrule
\addlinespace
Team size (\# FTEs) & Total number of full-time equivalent team members. \\
\addlinespace
\end{longtable}
\end{spacing}
```

---

## Multi-panel DiD
The cybercrime paper's densest format: average-treatment + heterogeneous-treatment columns across the top, three stacked panels (Total / Non-Diversifiable / Diversifiable Risk), each a coefficient-over-SE block. Uses `@{\extracolsep{5pt}} l*{11}{c}`, tight `\arraystretch{0.7}`, `threeparttable`, two-row rotated-ish column headers built from stacked `\multicolumn{1}{c}{}` cells, `\hdashline[0.3pt/2pt]` under panel titles, and `\cmark`/`\xmark` for the FE block. The notes block sits **outside** the table (a trailing `\singlespacing{\small{...}}`) because the table is in `landscape`.

```latex
\begin{landscape}
\begin{table}[H]
\caption{\textbf{Post-scam changes in risk-taking (treatment effects), 12-month}}
\label{tab:main12risk}
\centering
{\renewcommand{\arraystretch}{0.7}
\scriptsize
\begin{threeparttable}
\begin{tabular}{@{\extracolsep{5pt}} l*{11}{c}}
\toprule
& \multicolumn{2}{c}{\textbf{Average Treatment Effects}} & \multicolumn{9}{c}{\textbf{Heterogeneous Treatment Effects by Cybercrime Type}}\\
\cmidrule{2-3} \cmidrule{4-12}
 & All & All & \multicolumn{1}{c}{Ponzi} & \multicolumn{1}{c}{Give-} & ... \\
 & scams & scams & \multicolumn{1}{c}{scheme} & \multicolumn{1}{c}{away} & ... \\
 & (1) & (2) & \multicolumn{1}{c}{(3)} & \multicolumn{1}{c}{(4)} & ... \\
\midrule
\multicolumn{12}{c}{\textbf{\textit{Panel A: Total Risk}}}\\
\hdashline[0.3pt/2pt] \\[-1.3ex]
Post-scam $\times$ Victim & 0.0230\tstar & 0.0033 & 0.0604\tstar & -0.0495\tstar & ... \\
                          & (0.002) & (0.003) & (0.002) & (0.017) & ... \\
\addlinespace
Calendar-month FEs & \cmark & \cmark & \cmark & \cmark & ... \\
Scam-type FEs & \xmark & \cmark & \xmark & \xmark & ... \\
\addlinespace
Adj. R$^2$ & 0.001 & 0.018 & 0.002 & 0.000 & ... \\
No. obs. & 7,837,125 & 7,837,125 & 4,661,547 & 152,595 & ... \\
\bottomrule
\end{tabular}
\end{threeparttable}
}
\end{table}
\vspace{-10pt}
\singlespacing{\small{\noindent\textbf{Note:} These are difference-in-differences regressions ...
The first two columns show \textit{average} treatment effects; columns 3 to 11 show
\textit{heterogeneous} treatment effects by cybercrime type. Definitions of all variables
appear in Table~\ref{tab:variables}.}}
\end{landscape}
```
