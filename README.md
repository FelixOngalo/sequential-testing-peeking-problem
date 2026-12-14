# The Peeking Problem: Sequential A/B Testing in R

## Question
Product teams check A/B test results every day and stop when p < 0.05. How much does that inflate false positives, how do group-sequential boundaries and an always-valid test fix it, and what does early stopping cost in power and estimate accuracy?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- Simulated 40,000-visitor event log over 20 days with a known +1 point lift
- Messy raw log: arm labels in several spellings, mixed outcome codes, missing outcomes, duplicate events, with a cleaning log and sample-ratio check
- Five stopping rules written from scratch: fixed horizon, naive peeking (5 looks and daily), Pocock, O'Brien-Fleming and a mixture sequential probability ratio test
- Look-by-look analysis of the one experiment with boundaries and always-valid p-values
- 5,000-run simulations: false-positive rate (A/A), power, average sample size and the winner's curse at early stopping
- False-positive rate as a function of the number of looks, and sensitivity of the mixture SPRT to its prior width

## Tools
R, dplyr, tidyr, tibble, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tidyr", "tibble", "knitr"))
source("R/00_simulate_data.R"); source("R/01_clean_explore.R")
source("R/02_apply_rules.R"); source("R/03_simulation_study.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00-03
data/raw/     simulated event log
data/clean/   cleaned counts and results (.rds)
reports/      report.qmd
```

## Limitations
Binary outcome with equal daily traffic; five equally spaced looks for the group-sequential boundaries; no bias-corrected estimators.
