# Credit Risk Modeling

This Python notebook estimates the credit risk of a 10-year loan portfolio. It covers:
- **rating transition matrices**
- **probability of default (PD)**, **loss given default (LGD)** and **exposure at default (EAD)**
- **expected loss** by rating and year
- **stress testing**

Group project, Financial Risk Analytics & Management, BITS Pilani Hyderabad (Group 61).

## What's inside

- **Rating migration:** year-on-year transition matrices across AAA to D, as counts and probabilities, shown as heatmaps.
- **PD:** default probability by rating each year, plus portfolio PD and cumulative PD (41.6% by Year 5, 70.3% by Year 10).
- **EAD, LGD and expected loss:** EL = PD x LGD x EAD, by rating and year.
- **Stress tests:**
  - year-specific LGD shocks (1.20-1.45x), with stressed vs base EL by year
  - a severe rating-downgrade scenario on the final year

## Run it

The course-provided portfolio workbook (`Fram group 61.xlsx`) isn't included. To re-run, place it next to the notebook.

```bash
pip install pandas numpy matplotlib seaborn openpyxl tabulate jupyter
jupyter notebook credit_risk_modeling.ipynb
```

## Tech

Python, pandas, NumPy, matplotlib, seaborn
