# Mentored onboarding — interactive financial incentives calculator

**Live demo: [jaroslavag.github.io/mentorovane-zapracovanie](https://jaroslavag.github.io/mentorovane-zapracovanie/)** *(app content in Slovak)*

Interactive web application that calculates how much a Slovak employer can receive from the state when hiring a long-term unemployed candidate under the national programme **Financial Incentives for Employment** (Central Office of Labour, Social Affairs and Family — ÚPSVaR, sub-activity 1 "Mentored onboarding"). Based on the official document *Notice No. 8/2026/§54, Update No. 7* (effective 1 May 2026), the programme is funded by ESF+ / Programme Slovakia 2021–2027.

*Slovenská verzia: [README.md](README.md)*

![Landing screen with key figures and candidate profile](assets/01-uvod.png)

## What the app calculates

After entering a gross salary, the app instantly computes the total labour cost (TLC), the monthly subsidy from the Labour Office (80 % of TLC capped at €1,075.98/month), the mentor allowance (capped at €322.79/month), the employer's total costs over the mandatory 15-month horizon (9 months of subsidy + 6 months of obligatory job retention) and the resulting savings. All parameters — percentage, caps, durations — are editable and changes propagate instantly to all charts and tables. A toggle switches between the current Update No. 7 and the original 2024 rules.

![Interactive calculator with editable parameters and labour cost breakdown](assets/02-kalkulacka.png)

## Contents — 7 tabs

1. **Profile & eligibility** — model candidate profile and verification of conditions across jobseeker categories
2. **Financial calculations** — interactive calculator with labour cost breakdown and monthly cost chart
3. **Comparison of programme groups** — employer costs by candidate category (long-term unemployed, other disadvantaged jobseekers, NEET youth, non-eligible)
4. **Part-time: employee vs. student** — comparison of a subsidised part-time employee (0.5 FTE) with a student worker agreement, including the cumulative cost break-even point and a SWOT analysis
5. **Step-by-step guide for employers** — 7 steps from eligibility check to job retention, with a timeline of obligations
6. **Rights & obligations** — overview of commitments including subsidy repayment conditions
7. **Changes April 2026** — comparison of the original 2024 rules with Update No. 7 and project history

![Employer cost comparison by candidate category](assets/03-porovnanie-skupin.png)

![Part-time comparison with a student worker, cumulative cost break-even](assets/04-skrateny-uvazok.png)

### More views

| Employer guide | Rights & obligations | Changes 2026 |
|---|---|---|
| ![Step-by-step guide](assets/05-postup.png) | ![Rights and obligations](assets/06-prava-povinnosti.png) | ![Update No. 7](assets/07-zmeny-2026.png) |

## Technology

Single-file application (`index.html`) — plain HTML, CSS and vanilla JavaScript, no framework, no backend. Charts: [Chart.js 4](https://www.chartjs.org/) (CDN). Responsive design for mobile and desktop, hosted on GitHub Pages.

## Sources

Subsidy amounts, caps and durations are taken from the official ÚPSVaR document *Notice No. 8/2026/§54, Update No. 7*. Employer social contribution rates (36.2 %) are verified against multiple independent sources for 2026. The full list of sources is available in the app under the "Changes Apr 2026" tab.

## Disclaimer

The app is an **informational and indicative tool**, not a legally binding document. Programme parameters may change with future updates — before submitting an application, verify the current rules at [upsvr.gov.sk](https://www.upsvr.gov.sk) or directly with the relevant Labour Office.

---
*Ing. Jaroslava Guspanová · [LinkedIn](https://www.linkedin.com/in/jaroslava-guspanova/) · dashboard built with the help of AI*
