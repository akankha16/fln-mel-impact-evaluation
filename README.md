# fln-mel-impact-evaluation
Monitoring, Evaluation &amp; Learning (MEL) quasi-experimental Difference-in-Differences (DiD) impact evaluation of a Foundational Literacy &amp; Numeracy (FLN) program (Python, Pandas, SciPy, Seaborn).
# Monitoring, Evaluation & Learning (MEL): Foundational Literacy & Numeracy (FLN) Impact Evaluation

A quantitative **Monitoring, Evaluation, and Learning (MEL)** workflow evaluating learning outcomes, attrition bias, gender equity, and attendance dose-response across **400 students (Grades 3–5)** in **20 community learning centers** in Delhi-NCR using **Python** (`Pandas`, `NumPy`, `SciPy`, `Matplotlib`, `Seaborn`).

---

## Evaluation Framework & Methodology

1. **Data Quality & Attrition Audit:** Verified baseline score equivalence ($p > 0.05$) across 10 Intervention ($n = 200$) and 10 Control ($n = 200$) centers and evaluated longitudinal retention (**94.0%** overall retention; $n = 376$ complete baseline–endline panel).
2. **Difference-in-Differences (DiD) Impact Estimation:** Measured net pre–post score gains between Intervention and Control cohorts across Literacy and Numeracy assessments (0–100 scale), reporting statistical significance ($t$-tests) and Cohen's $d$ effect sizes.
3. **Subgroup & Equity Disaggregation:** Assessed learning gain parity across female and male learners and across grade levels (Grades 3–5).
4. **Process Monitoring (Dose-Response):** Evaluated the relationship between student attendance rates and learning gains against a **75%** attendance benchmark.

---

## Summary Impact Results (Retained Panel, $n = 376$)

| Assessment Domain | Control Baseline | Control Endline | Control Gain | Intervention Baseline | Intervention Endline | Intervention Gain | Net DiD Impact | $p$-value | Effect Size (Cohen's $d$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Literacy** | `49.21` | `55.10` | `+5.89` | `47.99` | `63.72` | `+15.73` | **`+9.83`** | `3.20e-41` | `1.56` |
| **Numeracy** | `43.51` | `49.29` | `+5.78` | `44.67` | `62.11` | `+17.44` | **`+11.66`** | `3.43e-49` | `1.76` |

---

## Key Program Insights

- **Statistically Significant Learning Gains:** Intervention centers achieved large, statistically significant net DiD improvements of **+9.83 points in Literacy** ($d = 1.56$) and **+11.66 points in Numeracy** ($d = 1.76$).
- **Gender-Equitable Delivery:** Female (`+16.94` numeracy gain) and male (`+18.12` numeracy gain) learners in Intervention centers achieved statistically indistinguishable outcomes ($p = 0.2707$), confirming inclusive classroom instruction.
- **Attendance Monitoring Benchmark:** Centers falling below the **75%** attendance benchmark are flagged for targeted parent follow-up and community mobilization.

---

## Repository Structure

```text
├── fln_mel_impact_evaluation.ipynb   # Executable MEL analysis notebook with statistical tests & embedded charts
├── fln_mel_program_data.csv          # Longitudinal baseline/endline student assessment dataset (N = 400)
└── README.md
