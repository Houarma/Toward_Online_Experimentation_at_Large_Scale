# Toward Online Experimentation at Large Scale

> A practitioner-oriented synthesis of variance estimation, variance
> reduction, and statistical-test selection for large-scale online
> randomized controlled experiments (A/B tests).

**Author:** Haphiz Ouarma — Data Science & Cloud Computing Engineering,
École Nationale des Sciences Appliquées d'Oujda (ENSAO), Morocco.

[GitHub](https://github.com/Houarma) ·
[Medium](https://medium.com/@ouarmahaphiz02) ·
[LinkedIn](https://www.linkedin.com/in/haphiz-ouarma-882670301)

📄 **[Read the paper (PDF)](paper.pdf)**

---

## Abstract

Online randomized controlled experiments — A/B tests — are the most widely
used scientific method for data-driven decision making in the technology
industry. This article synthesizes the practitioner and research literature
on large-scale online experimentation around three questions:

1. **Variance estimation & confidence intervals** — how to estimate variance
   correctly when the randomization unit differs from the analysis unit,
   using the Delta Method (Microsoft), and how to build confidence intervals
   for percentage change (Fieller vs. Delta Method + Edgeworth correction).
2. **Variance reduction** — stratification, post-stratification, CUPED, and
   CUPAC: how they work, how they compare, and how to choose among them in
   practice (single machine vs. distributed assignment, availability of
   pre-experiment data, unknown strata proportions).
3. **Statistical-test selection** — t-test vs. Mann–Whitney under skewness;
   Bucketization, Bootstrap, Linearization, and the Delta Method for global
   CTR metrics; the indispensable role of A/A sanity checks.

The article closes with open perspectives on **Autonomous Experimentation
for AI Systems** in the era of large language models.

## Repository structure

```
online-experimentation-paper/
│
├── paper.pdf                  # Compiled article (two-column, KDD-style)
│
├── main.tex                   # Master LaTeX file (preamble, title, abstract)
│
├── sections/
│   ├── introduction.tex       # §1  Introduction & measuring change
│   ├── variance_estimation.tex# §2  Delta Method, Fieller, confidence intervals
│   ├── variance_reduction.tex # §3  Stratification, post-strat, CUPED, CUPAC
│   ├── statistical_tests.tex  # §4  t-test, Mann–Whitney, global-CTR tests
│   └── conclusion.tex         # §5  Perspectives & conclusions
│
├── figures/                   # ← Place your simulation figures here
│   ├── ttest_vs_mannwhitney.png      (to add manually)
│   └── ctr_tests_comparison.png      (to add manually)
│
├── medium/
│   ├── medium_article.tex     # Medium-ready English version (single column)
│   └── medium_article.pdf     # Compiled Medium version + publishing guide
│
├── references.bib             # Full bibliography (real metadata & DOIs)
├── LICENSE                    # MIT (repo) + CC BY 4.0 (article content)
└── README.md
```

## Building the paper

Requirements: a TeX Live (or MiKTeX) distribution with `newtx` fonts.

```bash
# Recommended
latexmk -pdf main.tex

# Or manually
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

The Medium version compiles the same way from `medium/medium_article.tex`.

## Figures

Two simulation figures are referenced with framed placeholders in the PDF.
Drop your images into `figures/` with the exact names below, then replace
the `\figplaceholder{...}` command in the corresponding section with:

```latex
\begin{figure}[t]
  \centering
  \includegraphics[width=\columnwidth]{figures/ttest_vs_mannwhitney.png}
  \caption{...}
  \label{fig:ttest_vs_mannwhitney}
\end{figure}
```

| File | Referenced in |
|---|---|
| `figures/ttest_vs_mannwhitney.png` | `sections/statistical_tests.tex` |
| `figures/ctr_tests_comparison.png` | `sections/statistical_tests.tex` |

## Key references

- A. Deng, U. Knoblich, J. Lu. *Applying the Delta Method in Metric
  Analytics: A Practical Guide with Novel Ideas.* KDD 2018.
- A. Deng, Y. Xu, R. Kohavi, T. Walker. *Improving the Sensitivity of Online
  Controlled Experiments by Utilizing Pre-Experiment Data (CUPED).* WSDM 2013.
- H. Xie, J. Aurisset. *Improving the Sensitivity of Online Controlled
  Experiments: Case Studies at Netflix.* KDD 2016.
- R. Kohavi et al. *Online Controlled Experiments at Large Scale.* KDD 2013.
- J. Li, Y. Tang, J. Bauman. *Improving Experimental Power through Control
  Using Predictions as Covariate (CUPAC).* DoorDash Engineering, 2020.
- N. Marshalkin, D. Savenkov. *Practitioner's Guide to Statistical Tests.*
  VK Team, 2021.

The complete list with DOIs lives in [`references.bib`](references.bib).

## License

- **Code & LaTeX tooling** (this repository): [MIT License](LICENSE).
- **Article content** (text of the paper and `paper.pdf`):
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use,
  copy, adapt, and cite, including for academic purposes, **with mandatory
  attribution to the author**.

## Citation

```bibtex
@misc{ouarma2026experimentation,
  author = {Haphiz Ouarma},
  title  = {Toward Online Experimentation at Large Scale},
  year   = {2026},
  url    = {https://github.com/Houarma/online-experimentation-paper},
  note   = {Licensed under CC BY 4.0}
}
```

## Contributing

This article is open to debate and criticism — that is the point. Issues and
pull requests improving the derivations, the writing, or adding
reproducibility code for the simulations are welcome.
