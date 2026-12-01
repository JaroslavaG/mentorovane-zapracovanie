# Mentorované zapracovanie — interaktívny prepočet finančných stimulov

**Live demo: [jaroslavag.github.io/mentorovane-zapracovanie](https://jaroslavag.github.io/mentorovane-zapracovanie/)**

Interaktívna webová aplikácia, ktorá zamestnávateľovi prepočíta, koľko môže získať od štátu pri prijatí dlhodobo nezamestnaného uchádzača v rámci národného projektu **Finančné stimuly pre zamestnanosť** (ÚPSVaR, Aktivita 1, Podaktivita 1 — Mentorované zapracovanie). Vychádza z oficiálneho dokumentu *Oznámenie č. 9/2026/§54, Aktualizácia č. 8* (účinnosť od 14. 7. 2026), projekt je financovaný z ESF+ / Program Slovensko 2021–2027.

*English version: [README.en.md](README.en.md)*

![Úvodná obrazovka s kľúčovými číslami a profilom uchádzačky](assets/01-uvod.png)

## Čo aplikácia počíta

Zamestnávateľ zadá **cieľovú skupinu**, **schému pomoci**, **typ pracovnej zmluvy**, **dohodnutý a ustanovený týždenný pracovný čas** a **mesačnú hrubú mzdu pri tomto úväzku**. Aplikácia z toho okamžite prepočíta celkovú cenu práce (CCP), mesačný mzdový príspevok, maximum na mentora, náklady zamestnávateľa za celé obdobie podpory a udržania pracovného miesta a výslednú úsporu.

Pravidlá výpočtu podľa Oznámenia č. 9/2026/§54, Aktualizácie č. 8:

- **Pomer úväzku** = dohodnuté hodiny ÷ ustanovené hodiny. Mzda sa ním už ďalej nekráti — zadáva sa suma skutočne dohodnutá pre daný úväzok.
- **Mzdový príspevok** = nižšia zo súm *sadzba × CCP* a *1 075,98 € × pomer úväzku*, zaokrúhlená nadol na eurocent (str. 12). Sadzba je 80 % pri de minimis, pri štátnej pomoci 50 % (znevýhodnený zamestnanec) alebo 75 % (zamestnanec so ZP).
- **Maximum na mentora** = 322,79 € × pomer úväzku, zaokrúhlené nadol (str. 13–14). Suma je odvodená z priemernej mzdy v hospodárstve, **nie z mzdy prijímaného zamestnanca**, a počtom mentorovaných sa nenásobí. Uvádza sa ako orientačné maximum pri celých mesiacoch mentorovania.
- **Podmienky FSZ I.** — pri zmluve na dobu určitú alebo pri rozsahu pod 20 hodín týždenne aplikácia zobrazí nesplnenú podmienku a odhad príspevku pozastaví (str. 11). Hranica sa posudzuje v hodinách, takže napríklad 18,75 h z 37,5 h ju nespĺňa.
- **Podmienky FSZ II.** — podľa samostatného Oznámenia č. 2/2026 (str. 8–9) stačí zmluva na dobu najmenej 1 rok, minimum 20 hodín týždenne platí rovnako.
- **Podmienka DNO** — najmenej 12 po sebe nasledujúcich mesiacov evidencie, vyhodnotená z dátumu začiatku evidencie k dnešnému dňu. Výsledok je *splnenie podmienky DNO*; oprávnenosť posudzuje úrad.
- **CCP** = hrubá mzda × 136,2 % (odvody zamestnávateľa 36,2 %) — predpoklad modelu.

Doby podpory sa nastavia podľa zvolenej cieľovej skupiny; pri prepnutí zostane zadaná mzda aj hodiny:

| Cieľová skupina | Príspevok | Mentoring | Udržanie PM |
|---|---|---|---|
| **FSZ I. – prioritný balík** (DNO, ISCED 0–2, OZP a 50+, ZUoZ bez PPPZ) | 9 mes. | 3 mes. | 6 mes. |
| FSZ I. – ostatní ZUoZ / ostatní MUoZ NEET | 6 mes. | 2 mes. | 4 mes. |
| FSZ II. – neaktívne osoby v hmotnej núdzi (vlastné pravidlá) | 6 mes. | 2 mes. | 4 mes. |

Aplikácia má dva režimy. **Podľa oznámenia** sú sadzba, strop a doby odvodené a uzamknuté, takže strop nemožno omylom vypnúť. **Voľná simulácia** povoľuje vlastné parametre a je v rozhraní zreteľne označená. Pri chýbajúcom alebo neplatnom vstupe sa výpočet pozastaví s vysvetlením.

Kontrolné hodnoty (FSZ I., DNO, de minimis, doba neurčitá, ustanovených 40 h, celé mesiace):

| Úväzok | Hrubá mzda | Príspevok / mes. | Príspevok za 9 mes. | Mentor max. / mes. | Mentor max. za 3 mes. |
|---|---:|---:|---:|---:|---:|
| 20 h · 50 % | 800 € | 537,99 € | 4 841,91 € | 161,39 € | 484,17 € |
| 30 h · 75 % | 1 200 € | 806,98 € | 7 262,82 € | 242,09 € | 726,27 € |
| 40 h · 100 % | 1 600 € | 1 075,98 € | 9 683,82 € | 322,79 € | 968,37 € |

Vo všetkých troch prípadoch sa uplatní pomerne krátený strop, takže príspevok je rovnaký pri akejkoľvek vyššej mzde — pri plnom úväzku od 988 €. Nižšia mzda teda príspevok nezmenší, len zvýši podiel nákladov, ktorý pokryje. Predvolená mzda v kalkulačke je 1 600 € a dá sa ľubovoľne zmeniť.

![Interaktívny kalkulátor s upraviteľnými parametrami a rozpadom CCP](assets/02-kalkulacka.png)

## Obsah — 7 záložiek

1. **Profil & oprávnenosť** — modelový profil uchádzačky a overenie podmienok podľa jednotlivých kategórií ZUoZ
2. **Finančné prepočty** — interaktívny kalkulátor s výberom cieľovej skupiny, schémy pomoci a úväzku v hodinách, kontrolou podmienok FSZ I., samostatnou kartou mentora, rozpadom CCP a mesačným grafom nákladov
3. **Porovnanie skupín projektu** — náklady zamestnávateľa podľa kategórie uchádzača (DNO, ZUoZ, NEET, bez zvýhodnenia)
4. **Skrátený úväzok: zamestnanec vs. študent** — porovnanie NP FSZ s dohodou o brigádnickej práci študentov (DoBPŠ); používa **rovnaké výpočtové jadro** ako hlavný kalkulátor, takže pri rovnakých vstupoch dáva rovnaký príspevok aj maximum na mentora; obe hrubé mzdy, týždenné hodiny aj odvodová odpočítateľná položka sú editovateľné, súčasťou je rozklad rozdielu na mzdovú a odvodovú zložku, bod zlomu kumulatívnych nákladov a SWOT analýza
5. **Postup pre zamestnávateľa** — 7 krokov od overenia oprávnenosti po udržanie pracovného miesta, s časovým harmonogramom
6. **Práva & povinnosti** — prehľad záväzkov vrátane podmienok vrátenia príspevku
7. **Zmeny 2026** — Aktualizácia č. 8, porovnanie s pôvodným znením 2024, história projektu a porovnanie NP FSZ I. vs NP FSZ II.

![Porovnanie nákladov zamestnávateľa podľa kategórie uchádzača](assets/03-porovnanie-skupin.png)

![Skrátený úväzok — porovnanie so študentom na dohodu, priesečník kumulatívnych nákladov](assets/04-skrateny-uvazok.png)

> **Prečo sú mzdy editovateľné:** ak sa porovnáva skúsená zamestnankyňa pri 800 € s brigádnikom pri 700 €, takmer polovicu rozdielu v nákladoch po skončení príspevku (45 %) spôsobuje samotná výška mzdy, nie forma zamestnania ani ukončenie dotácie. Pri rôznych mzdách vychádza kumulatívny priesečník na 18. mesiac, pri rovnakej mzde 800 € až na ~33. mesiac. Modul preto rozdiel rozkladá na obe zložky a ponúka tlačidlo na zrovnanie miezd, ktoré izoluje čistý efekt NP FSZ.

### Ďalšie pohľady

| Postup pre zamestnávateľa | Práva & povinnosti | Zmeny 2026 |
|---|---|---|
| ![Postup krok za krokom](assets/05-postup.png) | ![Práva a povinnosti](assets/06-prava-povinnosti.png) | ![Aktualizácia č. 8](assets/07-zmeny-2026.png) |

## Čo priniesla Aktualizácia č. 8 (14. 7. 2026)

- **Bratislavský kraj už nie je vylúčený** — oprávneným územím sú všetky samosprávne kraje SR (46 úradov práce)
- **Prioritný balík** cieľových skupín je definovaný ako DNO + ISCED 0–2 + OZP a 50+ + ZUoZ bez PPPZ → 9 mes. príspevok, 3 mes. mentoring, 6 mes. udržanie
- **Krížová blokácia s NP FSZ II.** — predchádzajúca účasť uchádzača v ktorejkoľvek podaktivite NP FSZ II. u toho istého zamestnávateľa vylučuje mzdový príspevok aj príspevok na mentora
- **Schéma štátnej pomoci** (SA.120186) ako alternatíva pre firmy nad stropom de minimis — intenzita 50 % CCP (znevýhodnený zamestnanec) alebo 75 % CCP (zamestnanec so ZP)
- Harmonogram projektu predĺžený na 08/2024 – 12/2029

## NP FSZ I. vs NP FSZ II.

Od 1. 7. 2026 beží súbežne samostatný projekt **NP Finančné stimuly pre zamestnanosť II.** (Oznámenie č. 2/2026/§54, Podaktivita 1.1). **Nejde o pokračovanie ani náhradu** tohto projektu — má inú cieľovú skupinu:

- **NP FSZ I.** (táto aplikácia) — ZUoZ a MUoZ NEET, teda osoby **evidované ako uchádzači o zamestnanie**
- **NP FSZ II.** — NO/OvHN, **neaktívne osoby v hmotnej núdzi** podľa § 2 ods. 7 zákona o službách zamestnanosti, ktoré uchádzačmi o zamestnanie nie sú

Skupiny sa neprekrývajú. Podrobné porovnanie jedenástich parametrov je priamo v aplikácii v záložke „Zmeny 2026".

## Technológie

Jednosúborová aplikácia (`index.html`) — čisté HTML, CSS a vanilla JavaScript, bez frameworku a bez backendu. Grafy: [Chart.js 4](https://www.chartjs.org/) (CDN). Responzívny dizajn pre mobil aj desktop, hostované na GitHub Pages.

## Zdroje

Hodnoty príspevkov, stropy a doby trvania sú prevzaté z oficiálneho dokumentu ÚPSVaR *Oznámenie č. 9/2026/§54, Aktualizácia č. 8* (14. 7. 2026). Parametre NP FSZ II. z *Oznámenia č. 2/2026/§54, Aktualizácia č. 1* (1. 7. 2026). Sadzby odvodov zamestnávateľa (36,2 % — zdravotné 11 %, sociálne 25,2 %) sú overené pre rok 2026; konsolidačný balíček zvýšil zdravotné poistenie o 1 percentuálny bod len na strane zamestnanca, náklad firmy sa nemení. Náklady na študenta na DoBPŠ sú modelované podľa platných pravidiel: odvodová odpočítateľná položka 200 €, nad ňu starobné 14 % + invalidné 3 % + rezervný fond solidarity 4,75 %, z celej odmeny úrazové 0,8 % + garančné 0,25 %, zdravotné poistenie 0 % (študenti sú poistencami štátu). Kompletný zoznam zdrojov je v aplikácii v záložke „Zmeny 2026".

**Výhľad:** od 1. 1. 2027 sa odvodová odpočítateľná položka zvyšuje z 200 € na 300 € — v aplikácii ju možno prepnúť a scenár si prepočítať. Od 1. 1. 2028 sa má znížiť sadzba zdravotného poistenia zamestnávateľa; konkrétna výška zatiaľ nie je známa, preto ju model nezohľadňuje.

## Upozornenie

Aplikácia je **informačný a orientačný nástroj**, nie právne záväzný dokument. Parametre projektu sa menia pomerne často — od spustenia v roku 2024 vyšlo osem aktualizácií. Pred podaním žiadosti odporúčam overiť aktuálne znenie na [upsvr.gov.sk](https://www.upsvr.gov.sk) alebo priamo na príslušnom úrade práce.

---
*Ing. Jaroslava Guspanová · [LinkedIn](https://www.linkedin.com/in/jaroslava-guspanova/) · dashboard vytvorený s pomocou AI*
