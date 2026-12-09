## Zachary Chai

Data engineering, credit and finance analysis, and AI automation with evals. I build the work end to end: the source data, the pipeline that keeps it accurate, the model, and the memo that says what it means and what would break it.

### Data engineering

- **[bridge-pipeline](https://github.com/ZacharyChai/bridge-pipeline)**: a point-in-time macro warehouse for CRE credit conditions. 17 FRED/ALFRED series in a dbt star schema, with full revision history for the 10 that get revised, so a figure can be read as it stood on any past date. Snowflake, with DuckDB for a no-account build; Airflow, a read-only FastAPI layer, and 80 dbt tests enforced in CI.
- **[cmbs-loan-history](https://github.com/ZacharyChai/cmbs-loan-history)**: every monthly SEC filing for two CMBS deals, 225 since 2017, run through a Databricks (Free Edition) pipeline. Bronze, silver and gold Delta tables, with checks gating the gold layer: no duplicate keys, balances that roll forward to the cent, and a tie-out to the published snapshot.

### Credit and finance

- **[cre-credit-risk](https://github.com/ZacharyChai/cre-credit-risk)**: how much of a $1.6B 2017-vintage CMBS pool cannot refinance into its 2027 maturities? **44.6%** sits at Elevated or Acute risk on pro-forma DSCR at estimated takeout rates. A [live app](https://cre-credit-risk.streamlit.app/) runs the same logic on any uploaded loan tape.
- **[supply-chain-diversion-risk](https://github.com/ZacharyChai/supply-chain-diversion-risk)**: a diversion screen on Singapore and Hong Kong semiconductor trade, built on UN Comtrade flows and the US export-control timeline. One flag held up: China's share of Hong Kong's re-exports of chip-making equipment rose from **58% to 91%**. Two Singapore flags scored the same on the screen but did not survive rule-out to the same degree.
- **[ercot-bess-dispatch](https://github.com/ZacharyChai/ercot-bess-dispatch)**: a daily linear program schedules a 100 MW / 200 MWh battery at two ERCOT hubs, January 2023 to November 2026. After the RTC+B market change the day-ahead schedule's capture rate moved less than it did at placebo dates, a null. The naive real-time strategy's capture rate fell by more than any placebo move.

### AI automation

- **[freight-quote-triage](https://github.com/ZacharyChai/freight-quote-triage)**: an n8n agent that turns freight quote emails into priced quotes and knows when to hand one to a person. It calls three tools, and the escalation rules are enforced in code rather than in the prompt. On 82 synthetic, labeled requests, a second prompt version took decision accuracy from **96.0% to 98.7%** on the 75 cases both runs completed.

### Studies

Each one fixes its hypothesis and effect size before the outcome data is read, ships a placebo or permutation test, and reports a null as a null.

- **[minwage-did](https://github.com/ZacharyChai/minwage-did)**: did the January 2024 state minimum-wage increases cost retail jobs? A precise zero: best estimate -0.6%, 95% CI -86k to +8k jobs.
- **[ab-test-analysis](https://github.com/ZacharyChai/ab-test-analysis)**: a landing-page test read with the checks that decide whether the number can be trusted. A well-powered null: -0.16pp (p = 0.19) across 290K sessions.
- **[momentum-backtest](https://github.com/ZacharyChai/momentum-backtest)**: 12-1 momentum in about 90 current US large caps, 2004 to 2025. The long-short lost 3.6% a year net of costs. Survivorship bias in the sample is the main caveat.
- **[finbert-10k-sentiment](https://github.com/ZacharyChai/finbert-10k-sentiment)**: 10-K risk-factor tone does not predict returns. 0 of 25 regressions are significant across 376 filing-years, and FinBERT adds nothing over a word list.

### Also here

- **[churn-prediction](https://github.com/ZacharyChai/churn-prediction)**: an IBM Telco churn model (AUC 0.847) served as a [live endpoint](https://churn-prediction-8qvu.onrender.com/): one sklearn pipeline behind FastAPI with schema validation, tests and Docker, deployed on Render.
- **[GSU-Housing-Process](https://github.com/ZacharyChai/GSU-Housing-Process)**: housing check-in modeled AS-IS and TO-BE in Bizagi (BPMN). The redesign moves four in-person checks to one pre-arrival step.

### Tools

Python (pandas, scikit-learn, statsmodels, Hugging Face transformers), SQL, dbt, Snowflake, Databricks (PySpark, Delta Lake), DuckDB, PostgreSQL, Airflow, FastAPI, n8n, Docker, Terraform, GitHub Actions, Streamlit, Power BI, Tableau, Excel, Bizagi (BPMN), R, Stata

### Contact

[LinkedIn](https://linkedin.com/in/zach-chai) · [Tableau Public](https://public.tableau.com/app/profile/zachary.chai6091) · zachchainy@gmail.com
