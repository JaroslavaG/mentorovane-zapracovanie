# Mentorované zapracovanie — interaktívny prepočet finančných stimulov

**Live demo: [jaroslavag.github.io/mentorovane-zapracovanie](https://jaroslavag.github.io/mentorovane-zapracovanie/)**

Interaktívna webová aplikácia, ktorá zamestnávateľovi prepočíta, koľko môže získať od štátu pri prijatí dlhodobo nezamestnaného uchádzača v rámci národného projektu **Finančné stimuly pre zamestnanosť** (ÚPSVaR, podaktivita 1 — Mentorované zapracovanie). Vychádza z oficiálneho dokumentu *Oznámenie č. 8/2026/§54, Aktualizácia č. 7* (účinnosť od 1. 5. 2026), projekt je financovaný z ESF+ / Program Slovensko 2021–2027.

*English summary below.*

![Úvodná obrazovka s kľúčovými číslami a profilom uchádzačky](assets/01-uvod.png)

## Čo aplikácia počíta

Po zadaní hrubej mzdy aplikácia okamžite prepočíta celkovú cenu práce (CCP), mesačný príspevok ÚPSVaR (80 % CCP so stropom 1 075,98 €/mes.), príspevok na mentora (strop 322,79 €/mes.), celkové náklady zamestnávateľa za 15-mesačný horizont (9 mesiacov príspevku + 6 mesiacov povinného udržania pracovného miesta) a výslednú úsporu. Všetky parametre — percento, stropy, doby trvania — sú upraviteľné a zmeny sa okamžite premietajú do grafov a tabuliek. Súčasťou je aj prepínač medzi aktuálnou Aktualizáciou č. 7 a pôvodným znením z roku 2024.

![Interaktívny kalkulátor s upraviteľnými parametrami a rozpadom CCP](assets/02-kalkulacka.png)

## Obsah — 7 záložiek

1. **Profil & oprávnenosť** — modelový profil uchádzačky a overenie podmienok podľa jednotlivých kategórií ZUoZ
2. **Finančné prepočty** — interaktívny kalkulátor s rozpadom CCP a mesačným grafom nákladov
3. **Porovnanie skupín projektu** — náklady zamestnávateľa podľa kategórie uchádzača (DNO, ZUoZ, NEET, bez zvýhodnenia)
4. **Skrátený úväzok: zamestnanec vs. študent** — porovnanie NP FSZ (0,5 FTE) s dohodou o brigádnickej práci študentov, vrátane bodu zlomu kumulatívnych nákladov a SWOT analýzy
5. **Postup pre zamestnávateľa** — 7 krokov od overenia oprávnenosti po udržanie pracovného miesta, s časovým harmonogramom
6. **Práva & povinnosti** — prehľad záväzkov vrátane podmienok vrátenia príspevku
7. **Zmeny apríl 2026** — porovnanie pôvodného znenia 2024 s Aktualizáciou č. 7 a história projektu

![Porovnanie nákladov zamestnávateľa podľa kategórie uchádzača](assets/03-porovnanie-skupin.png)

![Skrátený úväzok — porovnanie so študentom na dohodu, priesečník kumulatívnych nákladov](assets/04-skrateny-uvazok.png)

### Ďalšie pohľady

| Postup pre zamestnávateľa | Práva & povinnosti | Zmeny 2026 |
|---|---|---|
| ![Postup krok za krokom](assets/05-postup.png) | ![Práva a povinnosti](assets/06-prava-povinnosti.png) | ![Aktualizácia č. 7](assets/07-zmeny-2026.png) |

## Technológie

Jednosúborová aplikácia (`index.html`) — čisté HTML, CSS a vanilla JavaScript, bez frameworku a bez backendu. Grafy: [Chart.js 4](https://www.chartjs.org/) (CDN). Responzívny dizajn pre mobil aj desktop, hostované na GitHub Pages.

## Zdroje

Hodnoty príspevkov, stropy a doby trvania sú prevzaté z oficiálneho dokumentu ÚPSVaR *Oznámenie č. 8/2026/§54, Aktualizácia č. 7*. Sadzby odvodov zamestnávateľa (36,2 %) sú overené z viacerých nezávislých zdrojov pre rok 2026. Kompletný zoznam zdrojov je v aplikácii v záložke „Zmeny apr. 2026".

## Upozornenie

Aplikácia je **informačný a orientačný nástroj**, nie právne záväzný dokument. Parametre projektu sa môžu meniť ďalšími aktualizáciami — pred podaním žiadosti odporúčam overiť aktuálne znenie na [upsvr.gov.sk](https://www.upsvr.gov.sk) alebo priamo na príslušnom úrade práce.

---

## English summary

Interactive single-page web app that calculates the financial incentives a Slovak employer can receive for hiring a long-term unemployed candidate under the national programme *Financial Incentives for Employment* (Labour Office, "Mentored onboarding" sub-activity, ESF+ funded). The user enters a gross salary and the app instantly computes the total labour cost, the monthly state subsidy (with official caps), mentor allowance, and the employer's total costs and savings over the mandatory 15-month horizon — including scenario comparisons across candidate categories and a part-time employee vs. student-worker cost break-even analysis with SWOT. Built as a single HTML file with vanilla JavaScript and Chart.js, hosted on GitHub Pages. Informational tool only, based on the official notice effective 1 May 2026.

---
*Ing. Jaroslava Guspanová · [LinkedIn](https://www.linkedin.com/in/jaroslava-guspanova/) · dashboard vytvorený s pomocou AI*
