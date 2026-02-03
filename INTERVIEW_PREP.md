# Apple Health Data Scientist Interview Prep (Technical)

This document turns your notes into a focused prep plan for the technical
interview and data challenge. Per your request, this plan does **not** include
SQL practice.

## Role summary (from your notes)
- Health strategic initiatives; research studies; product analytics
- Data types: HealthKit + sensor data (Apple Watch), engagement data
- Use cases: cohort analysis, retention, impact evaluation, user behavior
- Typical methods: statistics, logistic regression, random forest, predictive
  modeling, distributions, and causal reasoning
- Emphasis: reasoning, approach, feature evaluation, and communication

## Interview format to prepare for
- Technical interview -> data challenge -> live coding
- Realistic data scenario: time-based, semi-structured data
- Expectation: explain assumptions, method selection, and tradeoffs clearly

## Core technical areas to refresh (no SQL)
### 1) Data wrangling in Python
- pandas: joins, resampling, window features, missing data handling
- time series alignment: time zones, device wear time, irregular intervals
- cohort construction: eligibility windows, pre/post periods

### 2) Stats and causal reasoning
- Descriptive stats, distributions, outliers, skew
- Experiment design and quasi-experiments
  - difference-in-differences
  - matching / propensity scores (conceptual)
  - pre/post with controls; regression adjustment
- Bias sources: selection bias, survivorship, measurement error

### 3) Modeling and evaluation
- Logistic regression (interpretability, odds ratios, calibration)
- Random forest (nonlinearities, feature importance)
- Metrics: AUC, precision/recall, F1, calibration
- Cross-validation, leakage prevention, temporal splits

### 4) Product analytics with health data
- Retention / churn analysis
- Engagement measurement (wear time, activity adherence)
- Behavioral patterns (gaming a metric, device non-wear)
- Segment analysis (age, BMI group, condition, baseline activity)

## Likely question archetypes (and how to respond)
1) **Feature impact**: "Did joining program X increase calories burned?"
   - Define treatment/control, eligibility, pre/post window
   - Use diff-in-diff or regression adjustment
   - Check parallel trends and sensitivity
2) **Retention**: "Who drops off after 30 days and why?"
   - Define retention metric and cohort
   - Kaplan-Meier style curves or survival analysis conceptually
   - Segment by onboarding experience, baseline activity
3) **Gaming detection**: "Users log runs but do not run"
   - Identify suspicious patterns (no HR elevation, GPS off, odd cadence)
   - Build rules or model; consider false positives
4) **Wear time confounding**: "Engagement vs. sensor coverage"
   - Normalize metrics by wear time
   - Use wearable coverage as a covariate

## Data challenge preparation (Python-only)
### Practice prompts
- Build a cohort table from device events (start/end, daily aggregates)
- Compute retention for week 1, 4, 8, 12
- Detect activity sessions and estimate total active minutes
- Build a model to predict day-30 retention using day-7 features

### Code patterns to be fluent with
- `groupby` + `agg` + `resample`
- Rolling windows and lag features
- Handling missing data and partial days
- Temporal train/test split

## Communication checklist (what interviewers want to hear)
- Explain assumptions explicitly and check them
- Justify method choice (causal vs predictive)
- Call out confounding and measurement error
- Communicate uncertainty and next steps

## 10-day prep plan (compact)
Day 1-2: pandas time series + cohort building  
Day 3-4: causal reasoning + diff-in-diff practice  
Day 5-6: logistic regression + random forest + metrics  
Day 7: retention + survival concepts  
Day 8: mock data challenge (end-to-end notebook)  
Day 9: review + tighten explanations  
Day 10: live-coding drills (data wrangling + modeling)

## Minimal live-coding drill (suggested)
Given a dataset with:
- `user_id`, `timestamp`, `steps`, `heart_rate`, `wear_flag`, `program_joined`
Tasks:
1) Create a weekly table with steps, wear time, HR avg, and join status
2) Estimate impact of join on steps (pre/post, with control)
3) Build a simple model to predict 4-week retention

