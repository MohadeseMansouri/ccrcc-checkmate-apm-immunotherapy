# ccrcc-checkmate-apm-immunotherapy
Translational RNA-seq analysis of antigen presentation (MHC-I/II), costimulatory markers (CD80/CD86), and anti-PD-1 survival in clear cell renal cell carcinoma (CheckMate cohort).
# Antigen Presentation & Costimulatory Transcriptomics in ccRCC Immunotherapy (CheckMate Cohort)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MohadeseMansouri/ccrcc-checkmate-apm-immunotherapy/blob/main/notebooks/ccrcc_checkmate_apm_analysis.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Dataset](https://img.shields.io/badge/Dataset-CheckMate%20ccRCC%20(n%3D311)-orange)

A translational bulk RNA-seq and survival analysis evaluating whether baseline tumor expression of antigen-presentation machinery (**B2M**, **HLA-A/B/C**, **HLA-DRA**, **TAP1/2**, **PSMB8/9**, **NLRC5**, **CIITA**) and costimulatory markers (**CD80**, **CD86**) predicts clinical benefit and overall survival in clear cell renal cell carcinoma (**ccRCC**) treated with anti-PD-1 (**Nivolumab**) versus targeted therapy (**Everolimus**).

---

## 1. Scientific Motivation

In primary human ccRCC cultures, baseline antigen-presentation and costimulatory transcripts exhibit distinct regulatory profiles: **`B2M`** and **`HLA-DRA`** are coordinately inducible via IFN-γ signaling, whereas **`CD80`** remains transcriptionally refractory to acute single-agent pharmacological modulation.

This project extends those *in vitro* observations into a real-world clinical cohort (**CheckMate trials**, *Braun et al., Nature Medicine 2020*; `n = 311` patients with bulk RNA-seq) to test how these exact markers behave inside the human ccRCC tumor microenvironment (TME) and whether they stratify anti-PD-1 outcomes.

---

## 2. Cohort & Marker Panel

Data were retrieved directly from the official supplementary resource of *Braun et al. (Nature Medicine, 2020)*:

| Cohort Metric | Details |
| :--- | :--- |
| **Total Clinical Cohort** | 1,006 advanced ccRCC patients |
| **Matched Bulk RNA-seq Cohort** | **311 patients** (43,893 genes) |
| **Nivolumab (anti-PD-1) Arm** | `n = 181` (57 CB, 57 ICB, 67 NCB) |
| **Everolimus (mTORi Control) Arm** | `n = 130` (32 CB, 63 ICB, 35 NCB) |
| **Core Thesis Markers (4)** | `B2M`, `HLA-DRA`, `CD80`, `CD86` |
| **Extended APM & T-cell Panel (13)** | `HLA-A`, `HLA-B`, `HLA-C`, `TAP1`, `TAP2`, `PSMB8`, `PSMB9`, `NLRC5`, `CIITA`, `CD8A`, `GZMB`, `IFNG`, `CD274` |
| **Composite `APM_Score`** | Mean Z-score of 9 core MHC-I APM genes (`B2M`, `HLA-A/B/C`, `TAP1/2`, `PSMB8/9`, `NLRC5`) |

---

## 3. Key Findings

### A. Clinical Benefit & Co-Expression Structure
* **Baseline APM expression alone does not separate responders (`CB` vs. `NCB`):** Across Mann–Whitney U tests with Benjamini–Hochberg FDR correction, none of the 17 genes or `APM_Score` significantly separated `CB` from `NCB` in either Nivolumab (`p > 0.20`) or Everolimus (`p > 0.14`), reflecting the ccRCC paradox where baseline T-cell/APM transcript abundance alone is insufficient for anti-PD-1 response.
* **Decoupling of `CD80` from the `B2M`/`HLA-DRA` axis (`n = 311`, Spearman):** `B2M` and `HLA-DRA` were strongly co-expressed (`r = 0.76`) and correlated with cytotoxic T-cell infiltration (`CD8A`: `r = 0.50` and `0.45`) and `IFNG` (`r = 0.34` and `0.35`). In contrast, **`CD80`** showed the weakest coupling to `B2M` (`r = 0.12`) and `APM_Score` (`r = 0.25`), correlating most strongly with **`CD274` (PD-L1, `r = 0.35`)**.
* **Pathology validation (`ImmunoPhenotype`):** `CD8A` was significantly elevated in `Infiltrated` (`n = 79`, median `32.74`) versus `Desert` (`n = 21`, median `31.04`) tumors (`p < 0.0001`), confirming technical fidelity of the RNA-seq profiles.

![Thesis Markers vs Clinical Benefit and Correlation Heatmap](figures/fig1_checkmate_apm_response.png)

---

### B. Kaplan–Meier Overall Survival (Nivolumab Arm)
Median-split Kaplan–Meier survival analysis in the Nivolumab arm (`n = 181`) confirmed that higher baseline expression of `B2M` (`p = 0.867`), `HLA-DRA` (`p = 0.801`), `CD86` (`p = 0.195`), or `APM_Score` (`p = 0.237`; High median OS `19.6m` vs. Low `28.2m`) did not confer an overall survival advantage.

![Kaplan-Meier Overall Survival in Nivolumab Arm](figures/fig2_checkmate_km_os.png)

---

### C. Therapy-Specific Cox Regression: *PBRM1* & *Angio* Protect, Whereas Bulk *CD80* Associates with Worse OS
Univariate Cox proportional hazards models (per 1 SD increase for continuous markers) revealed strict **anti-PD-1 therapy specificity**:

| Feature | Nivolumab HR (95% CI) | Nivolumab *p*-value | Everolimus HR (95% CI) | Everolimus *p*-value |
| :--- | :---: | :---: | :---: | :---: |
| **`Angio` signature** | **0.77 (0.65–0.91)** | **0.0016** | 0.90 (0.76–1.07) | 0.2285 |
| **`PBRM1` mutation** | **0.50 (0.30–0.82)** | **0.0064** | 0.74 (0.44–1.23) | 0.2425 |
| **`CD80` (bulk RNA)** | **1.26 (1.03–1.55)** | **0.0265** | 1.09 (0.88–1.36) | 0.4255 |
| `CD86` | 1.19 (0.99–1.44) | 0.0623 | 1.06 (0.89–1.27) | 0.5086 |
| `Teff` signature | 1.19 (0.99–1.42) | 0.0636 | 1.09 (0.89–1.33) | 0.4036 |
| `CD8A` | 1.15 (0.96–1.36) | 0.1242 | 1.17 (0.95–1.43) | 0.1302 |
| `Myeloid` signature | 1.14 (0.95–1.37) | 0.1630 | 0.85 (0.69–1.05) | 0.1339 |
| `APM_Score` | 1.13 (0.94–1.37) | 0.1972 | 1.01 (0.82–1.24) | 0.9521 |
| `HLA-DRA` | 1.08 (0.90–1.30) | 0.4046 | 0.99 (0.81–1.20) | 0.8859 |
| `B2M` | 1.08 (0.90–1.29) | 0.4323 | 1.02 (0.83–1.25) | 0.8268 |

* **Multivariable Cox (Nivolumab, `n = 181`):** Adjusting simultaneously for `APM_Score`, `CD8A`, `Angio`, and `Myeloid`, **`Angio`** remained independently protective (`HR = 0.77, 95% CI 0.64–0.93, p = 0.0057`), while `APM_Score` remained non-significant (`HR = 1.15, p = 0.1934`).
* **Translational interpretation of the *CD80* paradox:** Because primary ccRCC tumor cells intrinsically lack `CD80` expression, elevated bulk `CD80` in patient tumors—co-varying with `PD-L1` (`CD274`)—likely reflects an inflamed, myeloid-rich, and exhausted TME rather than productive tumor-intrinsic costimulation.

![Univariate Cox Regression Forest Plot](figures/fig3_checkmate_cox_forest.png)

---

## 4. Repository Structure

```text
ccrcc-checkmate-apm-immunotherapy/
├── README.md
├── LICENSE
├── requirements.txt
├── data/
│   └── checkmate_apm_merged.csv
├── figures/
│   ├── fig1_checkmate_apm_response.png
│   ├── fig2_checkmate_km_os.png
│   └── fig3_checkmate_cox_forest.png
└── notebooks/
    └── ccrcc_checkmate_apm_analysis.ipynb


git clone [https://github.com/MohadeseMansouri/ccrcc-checkmate-apm-immunotherapy.git](https://github.com/MohadeseMansouri/ccrcc-checkmate-apm-immunotherapy.git)
cd ccrcc-checkmate-apm-immunotherapy
pip install -r requirements.txt
jupyter notebook notebooks/ccrcc_checkmate_apm_analysis.ipynb


