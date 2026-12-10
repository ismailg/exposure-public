# When Positive Relational Experiences Backfire: Exposure to Forgiving, Consistently Trusting Agents Lowers Subsequent Reciprocity

This repository contains the data, analysis code, and manuscript for a study investigating whether exposure to a forgiving, consistently trusting artificial partner improves cooperative behavior in trust games, and whether rejection sensitivity (RS) moderates this effect.

## Overview

In a randomized controlled online experiment, 206 participants pre-screened for high or low rejection sensitivity played repeated trust games (RTGs) against Hidden Markov Model (HMM)-based artificial investors. Participants were randomly assigned to interact with either an idealized partner (forgiving, free from pre-programmed trust withdrawals, and consequently investing more; Manipulation) or a standard human-like HMM agent (Control) during an exposure phase, before playing a final trust game. Contrary to expectations, exposure to the idealized partner *reduced* subsequent cooperation, a pattern consistent with a negative contrast effect.

## Repository Structure

```
.
├── article.Rmd          # Main manuscript with all embedded statistical analyses
├── article.pdf          # Rendered PDF of the manuscript
├── supplement.Rmd       # Supplementary information (model specifications, tables)
├── supplement.pdf       # Rendered PDF of the supplement
├── bib/
│   └── exposure.bib     # Bibliography (BibTeX)
├── apa.csl              # APA citation style
├── LICENSE              # CC BY 4.0
├── CITATION.cff         # How to cite this repository
├── data/
│   ├── d_finished.RData # Main experimental dataset (206 participants, trust game data)
│   ├── trans_prob_all.RDS# HMM transition probabilities
│   ├── mod_*.RDS        # Saved statistical model summaries (written by article.Rmd, read by supplement.Rmd)
│   ├── participant_slopes.RDS # Saved participant-level slope analysis
│   └── re_sensitivity.RDS     # Saved random-effects sensitivity analysis
└── figures/             # Static figures (HMM diagrams, experiment timeline)
```

## Reproducing the Analysis

### Requirements

- **R** (developed with R 4.5.1)
- **LaTeX** distribution (e.g., TinyTeX or TeX Live) for PDF rendering

### Key R Packages

```r
install.packages(c(
  "papaja", "bookdown", "tidyverse", "afex", "emmeans",
  "lsmeans", "depmixS4", "kableExtra", "flextable",
  "ggplot2", "gridExtra", "ggsignif", "magick", "patchwork",
  "lmerTest", "sjstats", "effectsize", "forcats"
))
```

### Rendering

To render the main manuscript:

```r
rmarkdown::render("article.Rmd")
```

To render the supplementary information:

```r
rmarkdown::render("supplement.Rmd")
```

Note: The first render of `article.Rmd` takes several minutes because the statistical models are fitted; later renders reuse the knitr cache. `supplement.Rmd` reads the saved model summaries in `data/`, which `article.Rmd` writes.

## Data Description

- **`d_finished.RData`**: The main analysis dataset containing trial-level trust game data for 206 participants across all experimental phases. Participants are identified by a neutral code (`id`, P001–P206). Key variables include `condition.f` (Control/Manipulation), `high_RS` (low RS/high RS group), `gameNum.f` (game phase), `investment`, `returns`, and `investorState` (latent HMM state).

## Citation

If you use these data or this code, please cite the article and this archive:

Guennouni, I., Koppe, G., & Korn, C. (2026). *Data, code and manuscript for: When Positive Relational Experiences Backfire: Exposure to Forgiving, Consistently Trusting Agents Lowers Subsequent Reciprocity* (Version 1.0.0) [Data set]. Zenodo. <https://doi.org/10.5281/zenodo.25052511>

## License

The manuscript, supplementary information, data, figures and analysis code in this repository are licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE`).

The independent dataset of human investor behavior that was used to train the HMM artificial investor is not part of this repository.
