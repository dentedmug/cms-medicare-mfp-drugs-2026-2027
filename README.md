# CMS Medicare Negotiated MFP Drugs & Part D Caps (2026–2027)

Open-source JSON reference dataset covering all **25 official CMS Medicare Drug Price Negotiation Program selections** — Cycle 1 (10 selections, effective **2026**) and Cycle 2 (15 selections, effective **January 1, 2027**) — alongside **Medicare Part D** annual out-of-pocket caps and **M3P (Medicare Prescription Payment Plan)** monthly smoothing rules.

Interactive Part D & M3P calculators and drug-by-drug cost breakdowns:
- **[RxCostCalc.com](https://rxcostcalc.com/)** — Free 2026–2027 Part D Out-of-Pocket & M3P Monthly Smoothing Calculator
- **[2027 MFP Drug List & 2026 CMS Negotiated Prices](https://rxcostcalc.com/negotiated-drugs/)** — Side-by-side baseline list price vs. negotiated MFP discount table

## Key 2026–2027 Program Notes (CMS Official Alignment)

- **25 Official Selections (21 Active in 2027)**: Semaglutide (**Ozempic / Rybelsus / Wegovy**) is consolidated as **1 CMS selection** ($274 30-day equivalent MFP vs. $959 baseline list price, **71.4% discount**).
- **4 Cycle 1 Exits Effective January 1, 2027**: **Entresto**, **Xarelto**, **Stelara**, and **Fiasp / NovoLog** were deselected by CMS for 2027 following bona fide generic/biosimilar entry (`mfpPrice2027Usd: null`).
- **6 Continuing Cycle 1 CPI-U Adjustments**: **Eliquis** ($237), **Jardiance** ($202), **Januvia** ($116), **Farxiga** ($183), **Enbrel** ($2,419), and **Imbruvica** ($9,571) reflect CMS's ~2.7% 2027 CPI-U inflation update.
- **Part D Annual Out-of-Pocket Cap**: **$2,100** in 2026 and **$2,400** in 2027 across covered Part D prescriptions.
- **M3P Monthly Smoothing**: Spreads remaining out-of-pocket costs across the remaining months of the calendar year at 0% interest (`(annualCap - ytdPaid) / remainingMonths`).

## Files

- `cms-negotiated-drugs-2026-2027.json` — All **25 CMS selections** (10 Cycle 1 + 15 Cycle 2) with 30-day baseline list prices, 2026/2027 MFP prices, 2027 program status (`active_cycle2`, `active_cpi_adjusted`, `exited_generic_biosimilar`), and CMS discount percentages.
- `part-d-caps-2026-2027.json` — 2026–2027 Part D out-of-pocket cap thresholds and M3P monthly smoothing formula.
- `LICENSE` — MIT License.
