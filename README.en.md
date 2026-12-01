# Mentored onboarding — interactive financial incentives calculator

**Live demo: [jaroslavag.github.io/mentorovane-zapracovanie](https://jaroslavag.github.io/mentorovane-zapracovanie/)** *(app content in Slovak)*

Interactive web application that calculates how much a Slovak employer can receive from the state when hiring a long-term unemployed candidate under the national programme **Financial Incentives for Employment** (Central Office of Labour, Social Affairs and Family — ÚPSVaR, Activity 1, Sub-activity 1 "Mentored onboarding"). Based on the official document *Notice No. 9/2026/§54, Update No. 8* (effective 14 July 2026), the programme is funded by ESF+ / Programme Slovakia 2021–2027.

*Slovenská verzia: [README.md](README.md)*

![Landing screen with key figures and candidate profile](assets/01-uvod.png)

## What the app calculates

The employer selects the **target group**, the **aid scheme** and the **contract type**, and enters the **agreed and standard weekly working hours** and the **monthly gross wage for that working time**. The app instantly computes the total labour cost (TLC), the monthly wage subsidy, the maximum mentor allowance, the employer's costs over the whole subsidy and job-retention period, and the resulting savings.

Calculation rules per Notice No. 9/2026/§54, Update No. 8:

- **Working-time ratio** = agreed hours ÷ standard hours. The wage is not reduced by it again — it is entered as the amount actually agreed for that working time.
- **Wage subsidy** = the lower of *rate × TLC* and *€1,075.98 × working-time ratio*, rounded down to the nearest cent (p. 12). The rate is 80 % under de minimis; under the state aid scheme 50 % (disadvantaged worker) or 75 % (worker with a disability).
- **Maximum mentor allowance** = €322.79 × working-time ratio, rounded down (pp. 13–14). The amount derives from the national average wage, **not from the hired employee's wage**, and is not multiplied by the number of mentees. It is shown as an indicative maximum for whole months of mentoring.
- **FSZ I conditions** — a fixed-term contract or fewer than 20 hours a week shows the unmet condition and suspends the subsidy estimate (p. 11). The threshold is checked in hours, so e.g. 18.75 h out of 37.5 h does not meet it.
- **FSZ II conditions** — under the separate Notice No. 2/2026 (pp. 8–9) a contract of at least one year is enough; the 20-hour weekly minimum applies equally.
- **Long-term unemployment condition** — at least 12 consecutive months of registration, evaluated from the registration start date as of today. The result is shown as *condition met*; eligibility is decided by the Labour Office.
- **TLC** = gross wage × 136.2 % (36.2 % employer contributions) — a model assumption.

Support periods follow the selected target group; switching keeps the entered wage and hours:

| Target group | Subsidy | Mentoring | Job retention |
|---|---|---|---|
| **FSZ I – priority group** (long-term unemployed, ISCED 0–2, disabled and 50+, no first regular job) | 9 mo. | 3 mo. | 6 mo. |
| FSZ I – other disadvantaged jobseekers / NEET youth | 6 mo. | 2 mo. | 4 mo. |
| FSZ II – economically inactive people in material need (own rules) | 6 mo. | 2 mo. | 4 mo. |

The app has two modes. **Per the notice**, the rate, cap and periods are derived and locked, so the cap cannot be switched off by accident. **Free simulation** allows custom parameters and is clearly labelled in the interface. A missing or invalid input suspends the calculation with an explanation.

Reference values (FSZ I, long-term unemployed, de minimis, open-ended contract, 40 h standard week, whole months):

| Working time | Gross wage | Subsidy / mo. | Subsidy over 9 mo. | Mentor max. / mo. | Mentor max. over 3 mo. |
|---|---:|---:|---:|---:|---:|
| 20 h · 50 % | €800 | €537.99 | €4,841.91 | €161.39 | €484.17 |
| 30 h · 75 % | €1,200 | €806.98 | €7,262.82 | €242.09 | €726.27 |
| 40 h · 100 % | €1,600 | €1,075.98 | €9,683.82 | €322.79 | €968.37 |

In all three cases the pro-rated cap applies, so the subsidy is the same at any higher wage — from €988 on a full-time contract. A lower wage therefore does not reduce the subsidy; it only raises the share of costs covered. The calculator defaults to €1,600, which can be changed freely.

![Interactive calculator with editable parameters and labour cost breakdown](assets/02-kalkulacka.png)

## Contents — 7 tabs

1. **Profile & eligibility** — model candidate profile and verification of conditions across jobseeker categories
2. **Financial calculations** — interactive calculator with target group, aid scheme and working hours, FSZ I condition checks, a separate mentor card, labour cost breakdown and monthly cost chart
3. **Comparison of programme groups** — employer costs by candidate category (long-term unemployed, other disadvantaged jobseekers, NEET youth, non-eligible)
4. **Part-time: employee vs. student** — comparison of a subsidised part-time employee with a student worker agreement; it uses **the same calculation engine** as the main calculator, so identical inputs give the identical subsidy and mentor maximum; both gross wages, the weekly hours and the social-contribution allowance are editable, with a breakdown separating the wage-level effect from the employment-form effect, the cumulative cost break-even point and a SWOT analysis
5. **Step-by-step guide for employers** — 7 steps from eligibility check to job retention, with a timeline of obligations
6. **Rights & obligations** — overview of commitments including subsidy repayment conditions
7. **Changes 2026** — Update No. 8, comparison with the original 2024 rules, project history and a comparison of programmes FSZ I vs FSZ II

![Employer cost comparison by candidate category](assets/03-porovnanie-skupin.png)

![Part-time comparison with a student worker, cumulative cost break-even](assets/04-skrateny-uvazok.png)

> **Why the wages are editable:** comparing an experienced employee at €800 with a student at €700 means almost half of the cost gap after the subsidy ends (45 %) comes from the wage level itself, not from the employment form or the end of the subsidy. At different wages the cumulative break-even lands at month 18; at an equal wage of €800 it moves out to roughly month 33. The module therefore splits the gap into both components and offers a button to equalise the wages, isolating the genuine effect of the programme.

### More views

| Employer guide | Rights & obligations | Changes 2026 |
|---|---|---|
| ![Step-by-step guide](assets/05-postup.png) | ![Rights and obligations](assets/06-prava-povinnosti.png) | ![Update No. 8](assets/07-zmeny-2026.png) |

## What Update No. 8 introduced (14 July 2026)

- **The Bratislava region is no longer excluded** — all self-governing regions of Slovakia are now eligible (46 labour offices)
- **Priority group** defined as long-term unemployed + ISCED 0–2 + disabled and 50+ + jobseekers without a first regular job → 9 months of subsidy, 3 months of mentoring, 6 months of retention
- **Cross-blocking with programme FSZ II** — if the candidate previously took part in any FSZ II sub-activity with the same employer, neither the wage subsidy nor the mentor allowance is granted
- **State aid scheme** (SA.120186) as an alternative for companies above the de minimis ceiling — intensity of 50 % TLC (disadvantaged worker) or 75 % TLC (worker with a disability)
- Programme timeline extended to 08/2024 – 12/2029

## Programme FSZ I vs FSZ II

Since 1 July 2026 a separate programme, **Financial Incentives for Employment II** (Notice No. 2/2026/§54, Sub-activity 1.1), runs in parallel. It is **neither a continuation nor a replacement** of this programme — it targets a different group:

- **FSZ I** (this app) — disadvantaged jobseekers and NEET youth, i.e. people **registered as jobseekers** with the Labour Office
- **FSZ II** — economically inactive people in material need under § 2 (7) of the Employment Services Act, who are **not** registered jobseekers

The two groups do not overlap. A detailed comparison of eleven parameters is available in the app under the "Changes 2026" tab.

## Technology

Single-file application (`index.html`) — plain HTML, CSS and vanilla JavaScript, no framework, no backend. Charts: [Chart.js 4](https://www.chartjs.org/) (CDN). Responsive design for mobile and desktop, hosted on GitHub Pages.

## Sources

Subsidy amounts, caps and durations are taken from the official ÚPSVaR document *Notice No. 9/2026/§54, Update No. 8* (14 July 2026). Parameters for programme FSZ II come from *Notice No. 2/2026/§54, Update No. 1* (1 July 2026). Employer contribution rates (36.2 % — 11 % health, 25.2 % social) are verified for 2026; the consolidation package raised health insurance by one percentage point on the employee side only, leaving the employer cost unchanged. Student costs under a student worker agreement are modelled per the applicable rules: a €200 social-contribution allowance, above which old-age 14 % + disability 3 % + solidarity reserve fund 4.75 % apply, plus accident 0.8 % + guarantee 0.25 % on the full amount, and 0 % health insurance (students are insured by the state). The full list of sources is available in the app under the "Changes 2026" tab.

**Outlook:** from 1 January 2027 the social-contribution allowance rises from €200 to €300 — the app lets you switch it and recalculate the scenario. From 1 January 2028 the employer health insurance rate is set to decrease; the exact figure is not yet known, so the model does not account for it.

## Disclaimer

The app is an **informational and indicative tool**, not a legally binding document. Programme parameters change fairly often — eight updates have been issued since the launch in 2024. Before submitting an application, verify the current rules at [upsvr.gov.sk](https://www.upsvr.gov.sk) or directly with the relevant Labour Office.

---
*Ing. Jaroslava Guspanová · [LinkedIn](https://www.linkedin.com/in/jaroslava-guspanova/) · dashboard built with the help of AI*
