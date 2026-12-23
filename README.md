# Construction Costs in Vancouver and Calgary, 2017–2026

**How fast has the cost of building a house risen in two of Western Canada's biggest cities, and what drives it?**

## What it is

A data analysis project using real Statistics Canada data to compare how the cost of building a single-detached house changed in Vancouver and Calgary from 2017 to 2026.

It started as a team project for STAT 305 (Introduction to Big Data Analysis) at Capilano University. I later revised it as a portfolio project.

## The data

- **Source:** [Statistics Canada, Table 18-10-0289-01: Building construction price indexes](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810028901)
- **Size:** 318,954 rows, downloaded directly by the notebook.
- **What the numbers mean:** the data uses a price index, where 2023 = 100. An index of 110 means building costs were about 10% higher than in 2023; 90 means about 10% lower. These are not dollar amounts.

## Questions

1. How have construction costs changed over time, and is the increase statistically significant?
2. How closely do Vancouver and Calgary move together, and does one grow faster?
3. Which parts of building a house (wood, concrete, insulation and others) are most closely tied to the total cost?

## Key findings

- **Costs rose sharply in both cities.** From 2017 to 2026, the index rose about **77% in Vancouver** (61.6 to 108.8) and about **106% in Calgary** (54.6 to 112.7).
- **The increase is statistically significant.** A linear regression shows costs rising about **6.0 index points per year in Vancouver** and **7.8 in Calgary** (p < 0.001 for both).
- **Growth was not steady.** Costs jumped in 2021 and 2022, especially in Calgary (about 31% and 21%). Because of this, the 2030 predictions (about 137 for Vancouver and 151 for Calgary) are rough estimates only.
- **The two cities move almost perfectly together** (correlation r = 0.99).
- **Calgary grew faster, but the difference is not statistically significant.** Average yearly growth was 9.9% in Calgary and 7.3% in Vancouver, but a paired t-test found no significant difference (p = 0.38), because yearly growth varied a lot and there are only 8 complete years to compare.
- **Wood and insulation are most closely tied to total cost** in both cities (p < 0.001).

## Methods

- **Data cleaning:** filtered the full table down to single-detached houses in each city, and averaged the quarterly values for each year.
- **Correlation:** measured how closely each city follows time and the other city.
- **Linear regression and residual checks:** measured the yearly trend and checked where a straight line does not fit well.
- **Hypothesis testing:** t-tests on the regression slopes, and a paired t-test comparing the two cities' yearly growth.
- **Multiple regression:** tested how the five building parts most linked to total cost relate to it, using quarterly % changes.

## Limitations

- **Only two cities.** The results may not apply to other Canadian cities.
- **Only 10 years of yearly data.** A small number of points makes predictions uncertain.
- **2026 is incomplete.** It only includes the first three quarters, so it is left out of the growth comparison.
- **The total is built from its parts.** Because the total index is calculated from the parts, a strong link between them is expected; the model mainly shows how much weight each part carries.
- **Correlation does not mean causation.** The two cities rising together does not mean one causes the other.

## How to run it

Open the notebook in Google Colab. No setup is needed: it downloads the data from Statistics Canada automatically.

[Open in Colab](https://colab.research.google.com/github/dishneetgill/construction-costs-vancouver-calgary/blob/main/revised_portfolio_version.ipynb)

 **Runtime → Run all**.

## Files

| File | What it is |
|---|---|
| `revised_portfolio_version.ipynb` | My revised portfolio version |
| `original_team_version.ipynb` | The original team project, unchanged |

## Built with

Python, pandas, matplotlib, SciPy, statsmodels and Google Colab.

## Authors

- **Original analysis:** Harjashan Singh and Dishneet Gill, STAT 305, Capilano University, Fall 2026.
- **Portfolio revisions:** Dishneet Gill, December 2026.

## AI acknowledgement
AI tools: ChatGPT helped with parts of the original code. Claude (Anthropic) helped with the portfolio revisions.
