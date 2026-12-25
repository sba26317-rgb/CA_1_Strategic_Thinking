# CA2 — Work Plan and Decision Log

**Module:** Strategic Thinking (CCT College Dublin) · **Assessment:** CA2 EDA, Data Preparation and Report (20%)
**Project:** Predicting DJIA Volatility Using Geopolitical Risk Indicators (continues CA1)
**Repository:** https://github.com/sba26317-rgb/CA_1_Strategic_Thinking
**Deadline:** 3 January 2027

This file records how the project is organised and why each decision was taken, so the work can be followed and reproduced. Machine learning modelling is **out of scope** for CA2 and is planned for semester two.

---

## 1. Methodology: CRISP-DM

The project follows CRISP-DM (Cross-Industry Standard Process for Data Mining), taught in Machine Learning Week 5 (*Project Management in Machine Learning*). It is iterative: each phase depends on the results of the previous one, and returning to an earlier phase is allowed. The Data Science Life Cycle (Sumathi et al., 2022; Strategic Thinking Week 4) follows the same logic and is cited as a complementary framework.

| CRISP-DM phase | What it involves (class definition) | CA2 report section | Status |
|---|---|---|---|
| 1. Business Understanding | Define objectives and requirements; translate them into a data problem; preliminary strategy | Strategic overview, Business understanding, Project plan | CA2 |
| 2. Data Understanding | Collect data; EDA; assess data quality | Data understanding (descriptive + inferential statistics) | CA2 |
| 3. Data Preparation | Select cases and variables; cleanse; transform variables | Data preparation | CA2 |
| 4. Modeling | Select and apply modelling techniques | — | Semester 2 |
| 5. Evaluation | Check whether the objectives were achieved | Findings & Recommendations (partial: what the data shows so far) | CA2 + Semester 2 |
| 6. Deployment | Make use of the results (e.g. a report for risk managers) | — | Semester 2 |

---|---|---|
| Discovery | Strategic overview, Business understanding, Project plan | CA2 |
| Data Preparation | Data understanding (EDA), Data preparation | CA2 |
| Model Planning | Choice of models | Semester 2 |
| Model Building | Training and evaluation | Semester 2 |
| Communicate Results | Findings and recommendations (CA2 partial), final report | CA2 + Semester 2 |
| Operationalize | Use of the forecast by risk managers | Semester 2 |

---

## 2. Data sources

| Source | Variable(s) | Role | How it is loaded |
|---|---|---|---|
| Yahoo Finance (`^DJI`) | Daily DJIA prices | Target (volatility) and baseline | `yfinance` |
| FRED (`VIXCLS`) | Daily VIX | Control variable | `read_csv` from the FRED URL |
| Caldara and Iacoviello (2022), daily GPR | `GPRD`, `GPRD_ACT`, `GPRD_THREAT` | Main predictors | `read_excel` from the GPR website (needs `xlrd`) |
| ACLED | Conflict events, fatalities | Additional predictors (optional) | Pending registration |
| GDELT | Event counts, tone | — | Excluded: data volume too large for the CA2 timeframe (documented as a challenge and as future work) |

Raw files are saved unchanged in `data_raw/`; cleaned and merged data go to `data_processed/`.

---

## 3. Decision log

| # | Decision | Rationale |
|---|---|---|
| D1 | Study period **2016–2025** | Same period as the final CA1 report, for consistency across the capstone. |
| D2 | Core sources DJIA + VIX + GPR; ACLED later if access is granted; GDELT excluded | Prioritise the sources that are open and easy to load; GDELT's size is a documented constraint. |
| D3 | Data loaded directly from the source (`yfinance`, FRED URL, GPR file) | Reproducible download; AI assistance with the download code is declared in the AI-use document. |
| D4 | Methodology: **CRISP-DM** (Machine Learning Week 5), with the Data Science Life Cycle (Sumathi et al., 2022; Strategic Thinking Week 4) as a complementary framework | The CRISP-DM phases match the sections required by the CA2 brief (Business understanding, Data understanding, Data preparation); it was taught in class. Revised on 23 Dec from the Data Science Life Cycle. The CA1 Gantt chart is updated for the timeline. |
| D5 | One notebook only: `notebooks/Hdip_BenjaminRojas_2026.ipynb` | Avoid editing or committing the wrong copy. |
| D6 | Unit of analysis: **week**, Saturday to Friday, labelled by the Friday | Converts the CA1 "five-day horizon" into a weekly frequency (about 5 trading days). |
| D7 | Weeks with fewer than 3 daily returns are removed | A standard deviation from 1–2 observations is unreliable (e.g. Christmas / New Year weeks). |
| D8 | Daily **log returns**: ln(P<sub>t</sub> / P<sub>t−1</sub>) on `Adj Close` (see D17) | Additive over time and standard in volatility analysis; `np.log` seen in Data Preparation Week 11. Uses `shift()`, which is outside the class materials. |
| D9 | Weekly realised volatility = standard deviation of the daily log returns in the week × 100, **not annualised** | Directly interpretable (% per day); correlations do not depend on scale. VIX remains in annualised % (noted in the report). |
| D10 | Daily VIX and GPR aggregated to the **weekly mean**; GPR mean uses all 7 days (incl. weekends) | Weekend geopolitical news affects Monday trading and must not be lost. |
| D11 | GPR columns kept: `GPRD`, `GPRD_ACT`, `GPRD_THREAT`; dropped: `GPRD_MA7`, `GPRD_MA30` (smoothed copies of `GPRD`), `N10D` (article count), `event` (sparse text) | Avoid near-duplicate variables; acts vs threats allows a business-relevant comparison. |
| D12 | Target = volatility of the **next** week (t+1); current-week volatility (t) kept as the baseline feature | Avoids look-ahead bias: the risk manager decides before the week starts, so only information available at that point can be used. The baseline matches the CA1 research question (price-only model). |
| D13 | Timeline with submission planned for 2 January 2027 and 3 January as buffer | Risk management: leaves time to fix upload or file problems. |
| D14 | ACLED cut-off date: 27 December 2026; without approved access it moves to limitations / future work | Protects the timeline; ACLED regional coverage also starts after 2016 for some regions (e.g. United States, 2020). |
| D15 | Inferential tests: Shapiro-Wilk, Pearson correlation, t-test (top-25% GPR weeks vs the rest), one-way ANOVA + Tukey across GPR quartiles; no OLS regression in CA2 | Each test answers a different business question (Statistical Techniques Weeks 03–10); modelling is semester 2. |
| D16 | Missing values and outliers decided after inspecting the data | In financial data, extreme weeks (e.g. COVID-19 in March 2020, invasion of Ukraine in 2022) may be the signal under study, not errors (Strategic Thinking Week 7). |
| D17 | Daily returns computed from **`Adj Close`** | For the DJIA, `Close` and `Adj Close` are identical because an index has no dividends or splits to adjust; `Adj Close` is kept so the code stays correct if individual stocks are analysed in semester 2. |
| D18 | VIX kept only on DJIA trading days (`isin`); no imputation | The 69 empty VIX values are US market holidays and the 27 extra values are holidays since mid-2022 (and 9 Jan 2025) on which Cboe computed the VIX while the NYSE was closed. Filling them would invent market days that never existed (Strategic Thinking Week 7: impute only values that existed but were lost). After the filter: 2,536 rows, 0 missing, same days as the DJIA. |
| D19 | Zeros in the GPR columns kept; no imputation | The zeros are treated as real measurements (no matching articles), not missing values: on the 69 days with a zero, between 151 and 1,100 newspaper articles were reviewed (`N10D`), and on 62 of the 63 days with `GPRD_ACT` = 0 the threats index was above 0. Impact on the weekly means is small: correlation of at least 0.998 between the versions with and without zeros. **Limitation:** 9 February 2025 is the only day with a zero in all three columns (333 articles reviewed; `GPRD` was 131.9 the day before and 121.0 the day after), so it is probably an error in the source. It is kept and declared because this cannot be confirmed; it affects one of 527 weeks (without it, that week's `GPRD` mean would be 18 points higher). |
| D20 | Weekly outliers **kept**: not removed, capped or scaled | The 1.5 × IQR rule (Strategic Thinking Week 7) finds 24 outliers in volatility, 12 in the VIX, 16 in `GPRD`, 17 in `GPRD_ACT` and 17 in `GPRD_THREAT`, all above the upper limit. They are real events, not errors: market outliers concentrate in 2020 (COVID-19) and geopolitical outliers in 2022 (war in Ukraine). They are part of what the project studies. `RobustScaler` (Machine Learning Week 6) is left for semester 2, fitted on the training data only. **Limitation:** 2020 and 2022 have a large weight in the results. |

New decisions are added to this table as the project progresses.

---

## 4. Way of working

- **Notebook structure:** each step has (1) a Markdown cell before the code explaining what is done and why, (2) the code, and (3) a Markdown cell after the code with the interpretation of the output.
- **Class materials first:** each technique is linked to the class week and file where it was taught; anything outside the class materials is flagged and justified.
- **Version control:** one commit per completed step, with a message that describes the work (e.g. `Weekly volatility target created`).
- **AI use:** Claude, Gemini and Copilot are used as assistants and reviewers. Their use is logged during the project and declared in a separate Word document submitted with the report.

---

## 5. Timeline and milestones

| Dates | Milestone | Planned commit |
|---|---|---|
| 23–24 Dec | Load DJIA, VIX and GPR; build the weekly dataset | #3 |
| 26–27 Dec | Data preparation: missing values, outliers, merge, target t+1 | #4–5 |
| 28–29 Dec | Descriptive EDA and visualisations | #6 |
| 30 Dec | Inferential statistics | #7 |
| 31 Dec–1 Jan | Report draft (~1,500 words) and updated Gantt chart | #8 |
| 2 Jan | Review, AI-use document, cover page, references, submission | #9 |
| 3 Jan | Buffer | — |

---

## 6. Open decisions

- ACLED access (decision by 27 December 2026, D14).
- Missing values, zeros and outliers are settled in D18, D19 and D20.

---

## References

Caldara, D. and Iacoviello, M. (2022) 'Measuring geopolitical risk', *American Economic Review*, 112(4), pp. 1194–1225.

Iqbal, M. (2026) *Machine Learning Project Management Methodologies* [Lecture slides]. Machine Learning, CCT College Dublin. *(Full reference to be verified.)*

Sumathi, S. et al. (2022) as cited in Ahmed, T. (2026) *Data Analytics Life Cycle, Research, Citing and Referencing* [Lecture slides]. Strategic Thinking, CCT College Dublin. *(Full reference to be verified.)*
