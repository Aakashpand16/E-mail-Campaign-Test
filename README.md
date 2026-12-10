# Email Campaign A/B Test: Lift, ROAS & Customer Value Analysis

Analysis of Kevin Hillstrom's MineThatData E-Mail Analytics Challenge dataset: 64,000 customers randomly assigned to a Men's email, a Women's email, or no email, with visits, conversions and spend measured over the following two weeks.

## Business question
Did the emails increase visits, conversions and revenue? Was it worth the cost? Who should get which email?

## Headline results
- Valid randomized test: no sample ratio mismatch (p = 0.90); arms balanced on all pre-test covariates.
- Both emails significantly lifted visit rate, conversion rate and spend per customer (Holm-corrected).
- Men's email: conversion 1.25% vs 0.57% control (+119%); spend per customer $1.42 vs $0.65 (+$0.77, 95% CI $0.48 to $1.05).
- Women's email: conversion 0.88% (+54%); spend per customer $1.08 (+$0.42, 95% CI $0.17 to $0.69).
- Under an assumed $0.10 cost per email: incremental ROAS 7.7x (Men's) and 4.2x (Women's); about $4.4K and $1.5K incremental gross profit at an assumed 40% margin.
- A segment-based targeting rule validated on held-out data did not beat sending the Men's email to everyone.

## Method
SRM and covariate balance checks, power/MDE analysis, two-proportion z-tests, Welch t-test and bootstrap CIs for spend, Mann-Whitney and winsorized robustness checks, Holm correction, ROAS/ROI/CPA with cost sensitivity, interaction tests and segment lift, cross-validated targeting policy (inverse-probability-weighted), projected CLV with sensitivity grid.

## Assumptions (not in the data)
Cost per email $0.10 (sensitivity $0.01 to $0.50), gross margin 40%, CLV: 3-year horizon, 50% annual retention, 10% discount rate. CLV is a projection from trailing 12-month spend, not a measured value.

## Files
- `hillstrom_email_ab_test.ipynb`: full analysis with outputs
- `outputs/`: charts (PNG) and result tables (CSV) for a dashboard
- Data: download the CSV from the MineThatData challenge page and place it in the same folder as the notebook (file name used in the notebook: `Kevin_Hillstrom_MineThatData_E-MailAnalytics_DataMiningChallenge_2008.03.20.csv`)

## Limitations
Two-week window; no unsubscribe or complaint metrics; email creative differs between arms; 2008 data; cost, margin and CLV inputs are assumptions.
