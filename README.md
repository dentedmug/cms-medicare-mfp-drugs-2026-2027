# CMS Medicare Negotiated MFP Drugs & Part D Caps (2026–2027)

Open-source JSON reference dataset covering **CMS Medicare Drug Price Negotiation Program** Maximum Fair Prices (MFP) for Cycle 1 (effective **2026**) and Cycle 2 (effective **2027**), alongside **Medicare Part D** annual out-of-pocket caps and **M3P (Medicare Prescription Payment Plan)** monthly smoothing rules.

Interactive Part D & M3P calculators and drug-by-drug cost breakdowns:
- **[RxCostCalc.com](https://rxcostcalc.com/)** — Free 2026–2027 Part D Out-of-Pocket & M3P Monthly Smoothing Calculator
- **[2027 MFP Drug List & 2026 CMS Negotiated Prices](https://rxcostcalc.com/negotiated-drugs/)** — Side-by-side baseline list price vs. negotiated MFP discount table

## Key Rules Summary

- **Part D Annual Out-of-Pocket Cap**: **$2,100** in 2026 and **$2,400** in 2027 across covered Part D prescriptions.
- **M3P Monthly Smoothing**: Allows enrollees to spread remaining out-of-pocket costs across the remaining months of the calendar year at 0% interest (`(annualCap - ytdPaid) / remainingMonths`).

## Files

- `cms-negotiated-drugs-2026-2027.json` — 27 Cycle 1 (2026) and Cycle 2 (2027) negotiated drugs with 30-day list prices, MFP prices, and CMS discount percentages.
- `part-d-caps-2026-2027.json` — 2026–2027 Part D out-of-pocket cap thresholds and M3P monthly smoothing formula.
- `LICENSE` — MIT License.
