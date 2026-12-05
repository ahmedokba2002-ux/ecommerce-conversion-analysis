# E-commerce conversion analysis

What separates a session that buys from a session that does not? This repo answers that with one year of session-level data from an online store: 12,330 sessions, 17 behavioural features, and a purchase flag.

The analysis is in a single Jupyter notebook, `ecommerce_conversion_analysis.ipynb`. It renders on GitHub with every chart inline, so the whole thing is readable without running anything.

**Open the notebook:** [ecommerce_conversion_analysis.ipynb](ecommerce_conversion_analysis.ipynb)

---

## The question

An online store gets a lot of traffic and a little of it buys. "What is our conversion rate" is the easy question. The useful one is **which sessions turn into purchases, and where the buying actually comes from**, because that is what tells a team where to spend attention.

## What the analysis found

| # | Finding |
| --- | --- |
| 1 | **15.5% of sessions buy** (1,908 of 12,330), one purchase every 6.5 sessions. |
| 2 | **22% of sessions carry 81% of the purchases.** Sessions with `PageValues > 0` convert at 56.3%; the other 77.9% convert at 3.9%. Retrospective only: `PageValues` is a Google Analytics value for the pages a visitor saw before completing a transaction, so it is only known once the session has bought. |
| 3 | **Depth is the behavioural headline.** Conversion rises from 4.6% in the bottom quintile of product pages viewed to 24.7% in the top, and exit rate runs the other way, from 27.2% in its lowest quintile to 2.2% in its highest. Descriptive, not causal: interested sessions browse more, so this says who buys, not what makes them buy. |
| 4 | **November is the store's month**: 25.4% conversion, 24.3% of sessions, 39.8% of purchases. May is the biggest traffic month (27.3% of sessions) but converts at 10.9%, below the 15.5% overall rate; February is the lowest at 1.6%, on only 184 sessions. |
| 5 | **New visitors convert almost twice as well as returning ones** (24.9% vs 13.9%), even though returning traffic is 86% of sessions. |
| 6 | **A four-segment view on two signals**: the "engaged, low exit" segment is 16.5% of sessions and 65.2% of all purchases; the two browsing segments are 78% of sessions and 19% of purchases. A retrospective grouping of past sessions, since one axis is `PageValues`. |

The recommendations in the notebook follow from those numbers: product-page depth is the strongest measure that does not depend on the outcome, so the top of the funnel (getting visitors from listings into product pages) is the real constraint rather than the checkout; the 700 engaged-but-exiting sessions are the first group to understand; and `PageValues` stays a description rather than a rule, because it is only defined once a transaction completes.

## The data

**Online Shoppers Purchasing Intention Dataset**, UCI Machine Learning Repository, donated 2018.

- Dataset page: <https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset>
- License: CC BY 4.0. The file is included here unmodified at `data/online_shoppers_intention.csv` with attribution.
- 12,330 sessions, 17 features, target `Revenue` (session ended in a purchase).
- Reference: Sakar, C.O., Polat, S.O., Katircioglu, M., Kastro, Y. (2019). *Real-time prediction of online shoppers' purchasing intention using multilayer perceptron and LSTM recurrent neural networks.* Neural Computing and Applications, 31, 6893-6908.

Known quirks, documented in the notebook rather than hidden: 125 exact duplicate rows (kept, no session id to separate them), and no January or April in the month field, so monthly conclusions are limited to the ten observed months.

## What's in the repo

```
ecommerce_conversion_analysis.ipynb   the analysis, with outputs and charts
data/online_shoppers_intention.csv    the dataset, unmodified
requirements.txt                      pandas, numpy, matplotlib
```

## How to run it

```bash
git clone https://github.com/ahmedokba2002-ux/ecommerce-conversion-analysis.git
cd ecommerce-conversion-analysis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook ecommerce_conversion_analysis.ipynb
```

The notebook reads `data/online_shoppers_intention.csv` with a relative path, so it runs from a fresh clone with no download step. Tested on Python 3.10 with pandas 2.3.3 and matplotlib 3.10.9.

## Approach

1. Audit before analysing: shape, dtypes, missing values, duplicates, month coverage, target balance.
2. Clean with a short, reversible list of changes (rename the target, seconds to minutes, ordered months, two derived engagement measures).
3. Describe before modelling: conversion by month, visitor type, weekend, and by quintiles of the behavioural measures.
4. Rank the signals with one comparable statistic (top decile minus bottom decile conversion), so the ranking is not an artefact of scale.
5. Turn the two strongest signals into a rule-based segmentation of past sessions that a marketing team can read without a model.
6. State the limitations: sessions not customers, correlation not causation, one store, one year, anonymous traffic codes.

---

Ahmed Okba, data analyst (SQL, Power BI, Python), Alexandria, Egypt.
