# Consumer credit risk and automated underwriting

**Isaac Adewole** · Excel and JavaScript · 500 synthetic applications · USD

**[Launch the Interactive Loan Decision Simulator](https://isaacadewole.github.io/consumer-credit-risk-underwriting/)**

A borrower could afford the payments on a $36,000 loan, yet the model declined her request. She had asked for $6,000 more than the policy allowed. **How many other applicants could qualify for a smaller loan under the same rules?**

I built an Excel underwriting model to explain each decision and test smaller offers. Across 500 applications, the model approved 73 additional requests, raising the simulated automatic approval rate from **12.4% to 27.0%**. Whether borrowers would accept those offers remains an open question.

[One-page case study](reports/Isaac_Adewole_One_Page_Case_Study.pdf) · [Full case study](reports/Isaac_Adewole_Credit_Risk_Case_Study.pdf) · [Dashboard](reports/Isaac_Adewole_Executive_Credit_Risk_Dashboard.pdf) · [Excel workbook](model/Credit_Risk_v1.2.xlsx) ·

## Try a decision

Explore the underwriting model directly in your browser. Start with a sample applicant or enter your own hypothetical figures to see how income, existing debt, credit score and loan size influence lending decisions.

For offline use, download [index.html](index.html) and open it in a browser. No installation is required.

- **Maya (A233)** starts with the $36,000 request. Select **Try this amount** to see why $30,000 qualifies at the same rate and term.
- **A002** qualifies for a smaller payment but still needs manual review. Expand **View the individual checks** to see why.
- **A276** passes every eligibility check. See why the internal risk score prompts a second look.

## What changed across the portfolio?

Of 411 declines, 89 requests exceeded only the loan limit and 81 failed only the monthly payment test. Existing debts left 57 of those 81 applicants with no room for another payment. I tested **113 smaller offers**. The model approved 73 and sent 40 to an underwriter.

| Scenario | Automatic approvals | Manual referrals | Declines | Approval rate | Amount approved |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original requests | 62 | 27 | 411 | 12.4% | $1,103,800 |
| Apply the $30,000 cap only | 120 | 58 | 322 | 24.0% | $2,843,800 |
| Also adjust loans to fit the payment limit | 135 | 67 | 298 | 27.0% | $3,002,087.74 |

Each row covers the same 500 applicants. Referrals await a decision. The separate review rule below is excluded from all three scenarios.

[![Dashboard showing 170 candidates, 73 additional approvals and $1,898,287.74 in additional approved loans under the combined scenario.](assets/counteroffer-results.png)](reports/Isaac_Adewole_Executive_Credit_Risk_Dashboard.pdf)

### Which offers would I pilot first?

I would start with applicants who exceeded only the $30,000 cap. They accounted for **91.66% of the additional amount approved**. But 35 of the 58 approved in this group had requested $50,000. I would track acceptance by the size of the shortfall and measure the time needed for 31 additional manual reviews.

The 15 approvals based on the monthly payment limit had little room for error. Adding just $1 to each applicant’s existing monthly debt payments pushed all 15 above the 40% limit. None of the 58 approvals in the first group crossed it.

### Where would I involve an underwriter?

The scorecard classified two original approvals worth **$48,000** as high risk. A separate test routed those applications to manual review, reducing automatic approvals from 62 to 60. For loans funded after review, I would record the approval rationale and check repayment at three and six months to inform future decisions.

## Inspect the Excel model

Open the workbook in desktop Excel. Start at `Dashboard!O51` and select a risk category. The panel updates while the charts retain the full portfolio.

| Worksheet | What to inspect |
| --- | --- |
| `Applicant_Data` and `Decision_Engine` | Follow A233 through income, debt payments, credit score and decline reasons. |
| `Credit_Policy` and `Risk_Scorecard` | Compare the eligibility thresholds with the weighted risk score. Of 84 low-risk applicants, 30 were declined and 10 required review. |
| `CounterOffer_Engine` | Trace how Excel uses `PV` to size the loan and `PMT` to check the new payment at 12% annual interest over the original term. |
| `Counteroffer_Analysis` | Compare approval amounts and referrals. Of 113 applicants reassessed, 42 moved to a lower risk band and 71 stayed in the same band. |
| `Portfolio_Analytics` | Compare borrowers, investigate declines and inspect the separate review test in Section 9. |
| `Model_Validation` | Review 18 documented functional tests and 15 portfolio checks. The functional tests record results and require manual reruns. |

The simulator uses the same rules as workbook v1.2. I checked all 500 records against Excel for decisions, risk scores, monthly payments, debt-to-income ratios, counteroffer amounts and outcomes. All matched. The simulator runs independently, so changes to Excel do not update its rules.

## Limits of the analysis

The data are synthetic. I assigned the scorecard weights using judgment. A better risk band does not establish a lower default rate. No loans were funded, so the results cannot establish acceptance, repayment, losses or profitability. Several workbook formulas end at row 501. Check those ranges and applicant IDs before expanding the sample.
