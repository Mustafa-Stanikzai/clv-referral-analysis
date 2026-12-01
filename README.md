# Customer Lifetime & Referral Value Analysis

**MBA Customer Relationship Management (CRM) case study, George Washington University School of Business**
Python · pandas · SciPy · Matplotlib · Jupyter

A members-only retailer grows through referrals. I cleaned and linked its member, membership and purchase data, calculated every member's **customer lifetime value (CLV)** and **customer referral value (CRV)**, and tested which customers refer the most and which referred customers spend the most.

## Key findings

**1. The first 500 members drive the program.** They are 11% of members but account for 36% of spending and 77% of all referrals.

![The first 500 members drive the program](chart4_early_members.png)

**2. Big spenders bring in more people, not better ones.** Referrers in the top spending quartile refer 5.7x more people than those in the bottom quartile (7.0 vs. 1.2), but the people they refer spend about the same in every group (p = 0.85, correlation = 0.00).

![Big spenders bring in more people, not better ones](chart3_spenders_vs_referrals.png)

**3. Age and gender don't predict referral behavior.** The differences in who refers (age p = 0.46, gender p = 0.89) and in how much referred members spend (age p = 0.90, gender p = 0.76) are not statistically significant.

## Data

| File | Rows | Contents |
|---|---|---|
| `Customer_List.csv` | 4,372 | Member ID, gender, age group code, ZIP code, payment card ID |
| `Membership_List.csv` | 4,372 | Application number, member number, referring member |
| `Purchases.csv` | 397,818 | Product, quantity, unit price, invoice date and time, payment card ID |

Purchases run from December 2010 to December 2011. The data was provided for the course and is not included in this repository.

## Cleaning

- **Purchases:** removed 5,274 exact duplicate rows, 39 items with a $0 price and 1,629 postage and fee rows that are not products (397,818 → 390,876 rows, $8.33M in spending)
- **ZIP codes:** cut ZIP+4 codes to 5 digits, restored leading zeros and blanked 8 invalid codes
- **Referrals:** marked 19 "referred by 0" records and 2 self-referrals as having no referrer, leaving 4,300 valid referrals from 1,365 referrers
- **Ages:** turned age group codes into readable labels (Under 18, 18–24, …, 56+)

## Method

1. **Link the data.** Purchases connect to members through the payment card. 1,696 members share a card with another member, so each shared card's spending is split 50/50. In total, $7.65M of spending is linked to members.
2. **CLV and CRV.** CLV is a member's own spending over the year. CRV is the total CLV of the members they referred. Every member is ranked by both.
3. **Statistical tests (SciPy).**
   - Who refers, by age and gender: chi-square tests
   - How much referred members spend, by age and gender: Kruskal-Wallis and Mann-Whitney tests
   - Whether big spenders refer bigger spenders: Kruskal-Wallis test and Spearman correlation

## Limitations

- The data covers one year, so CLV here is one year of spending, not a projection over a customer's lifetime.
- Spending on shared cards is split evenly because the data doesn't show who made each purchase.
- Members numbered 1–500 are assumed to be the earliest to join.

## Project structure

```
clv-referral-analysis/
├── clv_crv_analysis.ipynb   # full analysis, with all outputs
├── chart*.png               # charts from the notebook
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
```

Create a folder named `data` next to the notebook and put the three CSV files in it (`Customer_List.csv`, `Membership_List.csv`, `Purchases.csv`). Then open `clv_crv_analysis.ipynb` and run all cells. The notebook saves the charts to `charts/` and the CLV and CRV rankings to `outputs/clv_crv_rankings.xlsx`.

## Author

**Mustafa Walid Stanikzai**, MBA candidate, George Washington University School of Business

Built with AI-assisted development (Claude). All code was reviewed and run from start to finish.
