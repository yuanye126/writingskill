# Figures and Exhibits

The two manuscripts treat figures the same way they treat tables: a placeholder sits in the prose, the float itself lives in the collected "Exhibits" section after the references, each on its own `\clearpage`, with a notes block.

## The placeholder convention

Where a figure is discussed in the body, drop only a placeholder — never the figure itself:
```latex
\bigskip
\centerline{\textbf{[Place Figure~\ref{fig:aifunding} about here]}}
\bigskip
```
The cybercrime paper uses the slightly terser `\centerline{\bf [Place Figure~\ref{fig:...} about here.]}`. Match the file.

## Notes blocks for figures

Two patterns appear; both are acceptable, match the surrounding file.

**Centered `minipage` (AI paper):**
```latex
\begin{minipage}{0.9\textwidth}
\centering
\tiny
\textbf{Notes:} This figure presents mean values across agreement subsamples ...
\end{minipage}
```

**`\singlespacing{\small{...}}` block (cybercrime paper):**
```latex
\singlespacing{\small{\noindent\textbf{Note:} This graph plots ... Definitions of all
variables appear in Table~\ref{tab:variables}.}}
```

## 1. Single plot (binned scatter, event study)

```latex
\begin{figure}[htpb]
    \centering
    \caption{AI investment recommendations and investment outcomes}
    \includegraphics[width=0.7\textwidth]{Plots/15_aiscore_funding_binned.png}%
    \label{fig:aifunding}
\end{figure}
```
Binned scatter plots are described in prose with the number of bins, e.g. "The binned scatter plot (\# bins = 100) indicates a linear relation."

## 2. Subfigure grid (relating multiple variables)

Three-panel layout used for the AI-vs-human-vs-model relation figure. Note the corpus uses bare `\begin{subfigure}` (no width arg) plus `\includegraphics[width=0.49\textwidth]` and manual `\vspace`; the `\label` for the cross-reference is attached to the last subfigure.

```latex
\begin{figure}
     \centering
     \caption{Relation of AI, human, and human-built model's investment advice}
     \begin{subfigure}
         \centering
         \includegraphics[width=0.49\textwidth]{Plots/task11_ai_vs_human.png}
     \end{subfigure}
     \hfill
     \begin{subfigure}
         \centering
         \includegraphics[width=0.49\textwidth]{Plots/task11_ai_vs_benchy.png}
     \end{subfigure}
     \vspace{50pt}
     \begin{subfigure}
         \centering
         \includegraphics[width=0.49\textwidth]{Plots/task11_benchy_vs_human.png}
         \label{fig:aibenchyhuman}
     \end{subfigure}
\end{figure}
```
In the prose, report the R-squared and slope of each subpanel relation, e.g. "the top-left graph plots the linear relation ... with an R-squared of 7.3\% and a slope of 0.235."

## 3. Multi-panel event-study grid (landscape)

Used for time-structure-of-treatment-effects plots (total / diversifiable / non-diversifiable risk). Caption above, panels arranged 1-over-2, notes underneath in a `\singlespacing` block.

```latex
\begin{landscape}
\begin{figure}[H]
    \centering
    \caption{\textbf{Changes in post-scam risk-taking (treatment effects) over time}}
    \includegraphics[width=0.42\linewidth]{figures/totalRisk.png} \\ \vspace{5pt}
    \includegraphics[width=0.42\linewidth]{figures/Diversifiable.png} \hspace{25pt}
    \includegraphics[width=0.42\linewidth]{figures/NonDiversifiable.png}
    \label{fig:risktaking}
\end{figure}
\vspace{-15pt}
\singlespacing{\small{\noindent\textbf{Note:} These plots illustrate the time structure of the
treatment effects ... The graphs plot monthly coefficients from difference-in-differences models
for post-cybercrime months 1 to 24. Definitions of all variables appear in Table~\ref{tab:variables}.}}
\end{landscape}
```

## 4. Panel figure with captioned sub-parts (Panel A / Panel B)

When a figure has labeled panels, put the panel label in the caption and a `\caption*` (from `caption`) for the lower panel:
```latex
\begin{figure}[p]
  \centering
  \caption{\textbf{\centering Cybercrime on the Ethereum blockchain \\
    \small \centering \vspace{25pt} Panel A:} Funds transferred to fraudulent accounts, in \$}
  \vspace{5pt}
  \includegraphics[width=12cm]{figures/funds_lost.png}\label{fig:funds_lost}
  \caption*{\centering \textbf{\\ \vspace{10pt} \small Panel B:} Transactions to fraudulent
    addresses and the share of funds lost}
  \includegraphics[width=12cm]{figures/moneylost_share_cumsum_txns.png}
  \begin{quote}
    \footnotesize \textbf{Note:} The first figure shows the interquartile range, mean, and
    extremes ... The second figure shows cumulative transactions (left axis) and share of
    balance lost (right axis).
  \end{quote}
\end{figure}
```

## Exhibits ordering

After `\printbibliography`, open the collected floats with:
```latex
\clearpage
\section*{\huge Exhibits}\label{sec:exhibits}
```
Then place each figure/table on its own `\clearpage`. The conventional order mirrors the order of first reference in the text: relation/diagnostic figures, summary statistics, group comparison, correlation matrix, main results, then mechanism/subsample tables and their companion figures, then the appendix (see `document-structure.md`).
