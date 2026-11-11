# First 10 Patients

*First 10 neonates managed on the guideline after go-live 6/2/2026 (8 operated, 2 on the pre-surgical arm; 2 further patients excluded — ECMO, neuromuscular blockade). Baseline = the 12 operations 12/12/2025–5/20/2026. Epic MAR + flowsheet exports; medians unless stated; no identifiers. Updated 11/11/2026.*

![Summary](images/sedation_summary.png)

## The short version

- **Opioid exposure fell.** Per 24 h on a drip 3.15 → 1.01 MME/kg; over the CICU stay 10.3 → 2.1 MME/kg. On the I-chart 8 of 9 pathway points sit below the baseline mean and 3 are below the lower control limit.
- **Dexmedetomidine did not change** (14.1 → 12.1 mcg/kg per 24 h; no signal). Every operated baby arrived from the OR above 0.2 mcg/kg/h and 7 of 8 were still above it an hour later.
- **The nursing side works.** SBS 95% and rFLACC 96% of 4-hourly opportunities; every wean started within 24 h of eligibility; the step-1 bolus matched the hourly rate 97% of the time; morphine was the first drip in 7 of 10 (3 of 12 at baseline); acetaminophen q6h × 72 h given 100%.
- **No harm signal.** 0 unplanned extubations in 69.7 ventilator-days, 0 arrests, 0 line/tube dislodgements; rescue boluses per patient-day 1.91 → 1.73; wean steps reversed within 24 h 20% → 19%.
- **Guideline fidelity 74%** of 1,552 scoring, screening and dosing opportunities (bootstrap 95% CI 73–77%). 85% of the misses are CAP-D / WAT-1 screening.

## Cycle 2 targets — tracked per patient from here on

| # | Target | Now | What "done" looks like |
|---|---|---|---|
| 1 | **CAP-D at the end of every shift, both shifts** | 19% of shifts had a screen (58/303); of 143 screens only 18 were in the 16–19 / 04–07 window, 124 were 08:00–16:00 on days, 1 overnight | A CAP-D charted 16:00–19:00 on days and 04:00–07:00 on nights, scored on what you observed over the shift |
| 2 | **WAT-1 every shift while weaning** (≥5 opioid/benzodiazepine infusion-days) | 26% of at-risk shifts (33/126) | From the first wean step until 72 h after the last dose |
| 3 | **Starting regimen the moment the patient arrives** | 0 of 8 operated babies had all three on time — fentanyl → 0.5 within 2 h 2/5; morphine 0.02 by 6 h 3/5; dex → 0.2 within 1 h 1/8 (6/8 by 12 h) | APP/MD orders at the OR handoff: fentanyl to 0.5 now, morphine 0.02, dex to 0.2 now; RN asks if it isn't there |
| 4 | **Bolus first — three times — then raise the drip** | 59% of drip increases had a bolus in the prior 90 min (48/81); 21% had three or more (17/81) | Bolus = hourly rate → reassess at 30 min → repeat up to ×3 → then one increment; opioid for a pain score, dex for agitation |

## The charts

> 🖱️ **[Interactive version](https://rohinmoza.github.io/neonatal-sedation-guideline/charts.html)** — hover or tap any point for its value. Points are labelled B1–B12 (baseline) and P1–P10 (pathway) in surgery order; no dates.

**Run charts** (frozen baseline median; rule = 6+ on one side; status: longest run 5)
![Run charts](images/wiki_runcharts.png)

**I-chart, opioid per 24 h on a drip** (centre 3.15, UCL 5.61, LCL 0.69, aim 2.52)
![I-chart opioid](images/wiki_ichart_opioid_per24h.png)

**I-chart, dexmedetomidine per 24 h** (centre 13.8, limits 2.1–25.5; no signal)
![I-chart dex](images/wiki_ichart_dex_per24h.png)

**P-chart, bolus before a drip increase** (centre 71%; not moved)
![P-chart](images/wiki_pchart_bolus_before_increase.png)

Rare events (unplanned extubations, arrests): none yet, so there is nothing to plot as days-between-events; a g-chart starts with the first event.

## How these were made

One point per patient in index-surgery (or pathway-start) order, labelled B1–B12 / P1–P10 (no dates, because this wiki is public). I-chart limits = baseline mean ± 2.66 × mean moving range, frozen on the 12 baseline cases until an 8-point shift is confirmed. P-chart limits are 3σ for each patient's own number of drip increases. Run-chart centre lines are the baseline medians. The point values are in `spc_data.csv`; `make_spc_charts.py` regenerates every chart from the case file when the next patients are added. The PAS abstract uses the 10 operations immediately before go-live as its baseline; the numbers there differ slightly from this page (12-operation baseline) for that reason only.

## Next review

After patient 20, or at the monthly QI meeting, whichever comes first: recheck the run rules, recalculate I-chart limits only if the 8-point shift holds, and update the four target counters.
