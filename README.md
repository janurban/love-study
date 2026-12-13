# Feeling of Being Loved Does Not Increase Environmental Intention: Data, Materials, and Analyses

This repository contains the materials, anonymized data, and analysis scripts for the manuscript

> *Feeling of Being Loved Does Not Increase Intention to Purchase Ecological Products: Two Replications of Tang et al.’s (2025) Experiment* (manuscript submitted for publication).

The manuscript reports two preregistered, high-powered close replications of Experiment 1a of Tang et al. (2025), conducted in Czechia (Study 1, *N* = 1,000) and Poland (Study 2, *N* = 1,020), together with three pilot studies that prepared them. Participants recalled either a moment when they felt loved or an ordinary recent situation, and then rated their intention to buy EU-certified ecological products.

**Original study.** Tang, D., Chen, J., Jiang, Q., Huang, H., & Zheng, M. (2025). How feeling loved inspires the purchase of green foods. *Journal of Environmental Psychology, 102*, 102523. https://doi.org/10.1016/j.jenvp.2025.102523

## Main findings

| | Study 1 (Czechia) | Study 2 (Poland) |
|---|---|---|
| Effect of the induction on felt love (H2) | *d* = 0.32, 95% CI [0.19, 0.44] | *d* = 0.12, 95% CI [−0.01, 0.24]; *d* = 0.29 after excluding invalid texts |
| Effect on purchase intention (H1) | *d* = 0.02, 95% CI [−0.11, 0.14] | *d* = 0.05, 95% CI [−0.07, 0.17] |
| Mediation by self-esteem (H3) | Not supported | Not tested |
| Correlation of felt love and purchase intention | *r* = .16 | *r* = .24 |

Neither replication was successful. In both studies, any true effect on purchase intention was too small to have been reliably detected by the original study (small-telescopes test; Simonsohn, 2015).

## Preregistrations

- Study 1: https://osf.io/vfy5g/overview?view_only=5e910d70bd6b4f669ff74c3a16c4d0bf
- Study 2: https://osf.io/hfsp4/overview?view_only=95e69dd3a02d4ce0ac01b8a440c82395

Deviations from the preregistrations are listed in the Supplementary Materials of the manuscript (Table S3.1).

## Repository structure

Each study has its own folder. Every folder contains the questionnaire, the anonymized data, an R Markdown script that reproduces the analyses, and the rendered output of that script.

| Folder | Study | Country, *N* | Purpose |
|---|---|---|---|
| [`pilot1/`](pilot1) | Pilot Study 1 | Czechia, *N* = 104 | Tests the Czech vignette on ecological products (familiarity, knowledge quiz) and the reliability of the purchase intention scales |
| [`study1/`](study1) | Study 1 | Czechia, *N* = 1,000 | Preregistered replication of Tang et al. (2025, Experiment 1a), extended with a test of mediation by self-esteem |
| [`pilot2/`](pilot2) | Pilot Study 2 | Poland, *N* = 129 | Validates the Polish vignette (comprehension, virtue vs. vice perception) and the 10-item purchase intention scale (CFA, reliability) |
| [`pilot3/`](pilot3) | Pilot Study 3 | Poland, *N* = 194 | Validates the love-recall writing task (manipulation check, evaluation of the task) |
| [`study2/`](study2) | Study 2 | Poland, *N* = 1,020 | Preregistered replication of Tang et al. (2025, Experiment 1a) |

### Files in each folder

| File | Content |
|---|---|
| `questionnaire_*_anonymized.pdf` | The questionnaire as presented to participants, with an English translation |
| `data_*` | Anonymized participant-level data (`.csv`, `.sav`, `.RDS`, or `.xlsx`; see below) |
| `analysis_*.Rmd` | R Markdown script that reproduces all analyses of the study reported in the manuscript and its Supplementary Materials |
| `analysis_*.pdf` (Study 2 also `analysis_study2.md`) | Rendered output of the script, with all results and the R session information |

Data files by study:

| Study | Data file(s) | Format |
|---|---|---|
| Pilot Study 1 | `pilot1/data_pilot1.csv` | CSV (LimeSurvey export) |
| Study 1 | `study1/data_study1_anonymized.RDS` (also `.xlsx`) | R data file |
| Study 1 | `study1/codes_study1.RDS` (also `.xlsx`) | Codes assigned to the texts written in the manipulation task; the texts themselves are not published |
| Pilot Study 2 | `pilot2/data_pilot2.sav` | SPSS |
| Pilot Study 3 | `pilot3/data_pilot3_anonymized.sav` | SPSS |
| Study 2 | `study2/data_study2_anonymized.sav` | SPSS; includes the final codes of the written texts |

`study1/logo_study1.png` is the logo of ecological products shown to participants in the vignette of Study 1.

## Reproducing the analyses

All analyses were run in R 4.5.1. Each script is self-contained: by default it downloads its data file directly from the anonymous repository https://anonymous.4open.science/r/love-study-7D84/, so it can be run without downloading the repository first.

1. Install R (≥ 4.5) and the packages the script needs (listed at the top of each script):

   ```r
   # Pilot Study 1
   install.packages(c("dplyr", "readr", "knitr", "psych", "GPArotation", "rmarkdown"))
   # Pilot Study 2 and Study 2
   install.packages(c("haven", "dplyr", "knitr", "lavaan", "rmarkdown"))
   # Pilot Study 3
   install.packages(c("haven", "dplyr", "knitr", "rmarkdown"))
   # Study 1 (loaded with pacman)
   install.packages(c("pacman", "car", "psych", "GPArotation", "mediation",
                      "pwr", "effsize", "knitr", "tidyr", "dplyr", "rmarkdown"))
   ```

2. Open the script in RStudio and click **Knit**, or render it from the R console, for example:

   ```r
   rmarkdown::render("study2/analysis_study2.Rmd")
   ```

3. To run a script on a local copy of the data instead of downloading it, change the data parameter in the script's header to the local file path (`params: data:` in the pilot studies and Study 2; `data_url` and `codes_url` in Study 1), or pass it when rendering:

   ```r
   rmarkdown::render("study2/analysis_study2.Rmd",
                     params = list(data = "study2/data_study2_anonymized.sav"))
   ```

   The scripts of the pilot studies and Study 2 accept a local path directly. Study 1 reads its two files with `download.file()`, so for a local copy give a `file://` address (for example, `file:///path/to/study1/data_study1_anonymized.RDS`).

Notes:

- **Study 1 bootstrap.** The mediation model uses 5,000 bootstrap resamples (`n_boot`), and the confidence intervals of Cohen's κ use 2,000 (`n_boot_kappa`), with `seed: 1234`. These can be lowered in the header for a quicker run; the reported results use the default values.
- **Steps that are not run.** The Study 1 script includes, for transparency, the code that anonymized the raw LimeSurvey export and combined the coders' codes of the written texts. These chunks are set not to run, because they need the raw files, which are not published.
- **Correspondence with the manuscript.** The scripts of the pilot studies and Study 2 end with a section comparing their results with the numbers reported in the manuscript and noting any differences. The Study 1 script links each analysis to the preregistration and notes where the script, the preregistration, and the manuscript differ.
- **SPSS conventions.** The scripts for Pilot Studies 2–3 and Study 2 reproduce analyses originally run in SPSS (Levene's test based on the mean, noncentral-*t* confidence intervals for Cohen's *d*, McDonald's ω from a one-factor maximum-likelihood model).

## Privacy

All data are anonymized. Information that could identify participants was removed before publication. The texts that participants wrote in the manipulation task are not published, because they describe personal experiences; only the codes assigned to them are included.

## Ethics

The studies received ethical approval from the authors' institutions in Czechia and Poland. Participants gave informed consent before taking part.

## Citation and contact

This repository has been anonymized for peer review. The full reference of the manuscript and the authors' contact details will be added after the review process. If you use these materials or data, please cite the manuscript.
