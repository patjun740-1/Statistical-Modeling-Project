# Who Responds to Promotional Email?
### Modeling heterogeneous treatment effects with a binomial GLM (logistic regression)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-GLM-4B8BBE)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white)
![Method](https://img.shields.io/badge/Method-Binomial%20GLM%20%7C%20MLE-800000)

A retailer ran a randomized email experiment on **64,000 customers**: a men's merchandise email, a women's merchandise email, or no email. This project estimates **whether an email causes purchases** and **which customers respond more**, then tests whether a model-based **targeting rule** beats emailing everyone.

**📄 [Read the full report (HTML)](https://htmlpreview.github.io/?https://github.com/patjun740-1/Statistical-Modeling-Project/blob/main/Group05_Final_Report.html)** · **📓 [View the notebook](https://nbviewer.org/github/patjun740-1/Statistical-Modeling-Project/blob/main/Group05_Final_Report.ipynb)** · **📊 [Slides (PowerPoint)](Group05_Final_Presentation.pptx)**

---

## Key findings

| Question | Result |
|---|---|
| **Do emails cause purchases?** | Yes. The **men's email** raises the 2-week purchase rate from 0.57% to 1.25% (**odds ratio 2.21**, +0.68 percentage points, about 7 extra buyers per 1,000 emails). The **women's email** raises it to 0.88% (**OR 1.55**, +0.31 pp). |
| **H1: Do recent buyers respond more?** | **No** (LR test p = 0.147). Recent customers buy more *with or without* email. The email adds about the same ~0.7 pp at every recency. |
| **H2: Does a matching email work better?** | **Borderline yes** (p = 0.048). The women's email works only for customers with women's purchase history (OR 2.12 vs 1.17). The men's email works for everyone. |
| **H3: Does targeting beat emailing everyone?** | **For the women's email.** Targeting the top half by predicted lift gives **4.5 vs 3.1** extra purchases per 1,000 emails and keeps **72%** of the gain with half the emails. The men's email shows no gain from targeting. |
| **Out-of-sample prediction** | Covariates improve held-out log loss by **~2.5%** over an intercept-only benchmark. The model is well calibrated, with no overfitting. |

**Recommendation:** send the men's email to everyone, and send the women's email only to customers who have bought women's items.

---

## Data

[Kevin Hillstrom's MineThatData E-Mail Analytics and Data Mining Challenge (2008)](http://www.minethatdata.com/Kevin_Hillstrom_MineThatData_E-MailAnalytics_DataMiningChallenge_2008.03.20.csv), also available in TensorFlow Datasets as `hillstrom`.

- **64,000 customers** who purchased in the past 12 months, one row per customer
- **Randomized treatment:** men's email / women's email / no email (≈21,300 each)
- **Outcome:** purchase within two weeks (rare: **0.90%**, 578 purchases)
- **Covariates:** recency, past-year spend, past purchase category, new-customer flag, channel, zip code

The notebook downloads the CSV directly from the link above, so no local data file is needed.

---

## Approach

| Step | What we did |
|---|---|
| **1. Data checks and EDA** | Quality checks; duplicates explained by a $29.99 spending floor; log-transformed skewed spend; **randomization check** (all standardized mean differences < 0.01) |
| **2. Model specification** | Binary outcome → **binomial GLM with a logit link**. Model 1: email arms + covariates (average effect). Model 2: adds email × recency (H1) and email × past category (H2). |
| **3. Estimation** | **Maximum likelihood**, solved numerically by IRLS (Newton / Fisher scoring). Verified by hand: score = 0, negative-definite Hessian, standard errors from the Fisher information |
| **4. Variable selection** | Rule fixed in advance: treatment forced in, hypotheses tested (not searched), remaining covariates chosen by **backward stepwise BIC**. Checked with likelihood-ratio tests, AIC/BIC and **5-fold cross-validation** |
| **5. Inference** | Wald CIs, likelihood-ratio tests for H1/H2, group-specific odds ratios via linear combinations (c′Vc), predicted probabilities with confidence intervals |
| **6. Diagnostics** | Pearson and deviance residuals, leverage and Cook's distance, VIF, robust (HC0 sandwich) standard errors |
| **7. Prediction** | 70/30 train/test split: log loss, Brier score, calibration plot; cross-validated uplift ranking for the H3 targeting test |
| **8. Sensitivity** | How predicted purchase probability, lift and odds ratios change with recency and past spend; marginal effects ∂p/∂x = β·p(1−p) |

---

## Repository contents

| File | Description |
|---|---|
| [`Group05_Final_Report.ipynb`](Group05_Final_Report.ipynb) | Final report as a Jupyter notebook. Reproduces every result from start to finish. |
| [`Group05_Final_Report.html`](Group05_Final_Report.html) | Full-run HTML export of the notebook (all outputs and charts) |
| [`Group05_Final_Presentation.pptx`](Group05_Final_Presentation.pptx) | 15-minute final presentation |
| [`requirements.txt`](requirements.txt) | Python packages needed to run the notebook |

---

## How to reproduce

```bash
git clone https://github.com/patjun740-1/Statistical-Modeling-Project.git
cd Statistical-Modeling-Project
pip install -r requirements.txt
jupyter nbconvert --to html --execute Group05_Final_Report.ipynb
```

Or open the notebook in Jupyter, VS Code or Google Colab and choose **Run All**. Random seeds are fixed, so every number matches the report and slides.

---

## Limitations

- The "Both categories" segment is small (20 control-group purchases), so its estimates are the least precise.
- H2 (p = 0.048) sits right at the 5% threshold, and several tests were run, so it's treated as suggestive.
- One campaign from 2008, a two-week window, and no cost or margin data: results describe purchase **probability**, not profit.

**Possible extensions:** a multinomial model for no visit / visit / purchase, a gamma regression for spend among buyers (revenue per email), and adding email cost for a profit-based targeting rule.

---

## Authors

**Group 05:** JungYoung (Patrick) Jun and Ruby Kang
Final project for *Statistical Models*, MS in Applied Data Science, University of Chicago (Autumn 2026)

*Generative AI (Claude, Anthropic) assisted with drafting code and slides. Every result was run and checked by the team.*
