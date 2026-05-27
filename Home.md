# CICU Neonatal Sedation Guideline: Project Wiki

This wiki tracks the ongoing work behind the [CICU Neonatal Sedation Guideline](https://rohinmoza.github.io/neonatal-sedation-guideline/). The published guideline is the authoritative clinical reference. **This wiki is not for bedside use.** Use it to follow what the project group is discussing, deciding, and planning.

> ⚠️ **Clinical use:** Always follow the [published guideline](https://rohinmoza.github.io/neonatal-sedation-guideline/). Wiki content is *under discussion* and may not reflect current practice.

---

## ⭐ What's the big deal? (Start here)

New to this? Here's what makes the guideline different, in 30 seconds.

- **🩺 Nurse-driven by design.** The first escalation steps are RN-directed. The bedside nurse acts on scores immediately, before a provider is called. Faster response, clearer ownership.
- **🎯 One standard approach, not ten.** A single predictable pathway, so the plan doesn't depend on who's on service.
- **💊 Morphine-first.** Lowest opioid exposure in our data, and best studied in neonates.
- **📋 Score-driven escalation.** Dose changes follow actual sedation/pain scores, not guesswork.
- **🌉 Tighter bridging.** Start the bridge only if you expect the drip off within 48–72h.

> 📊 Want the data behind these choices? See [Data Highlights](#-data-highlights-why-our-guideline-looks-like-this) below.

---
## 🚀 Go-live: June 2 + how we'll measure it

**The guideline goes live June 2.** We'll report interval findings after the **first 10 patients** complete the pathway, so the team can see early signal and we can course-correct fast.

**🎯 SMART aim:** 20% reduction in opioid (MME), benzo (ME), and dexmedetomidine/clonidine exposure, plus IV/enteral overlap, within 6 months, in neonates < 30 days.

We're tracking three families of measures. 🟣 = live at go-live · 🟡 = manual or Epic build needed.

**⚙️ Process — are we following the guideline?**
| Measure | Source |
|---|---|
| 🟣 Starting infusion dose vs. guideline | MAR (guideline-defined) |
| 🟣 Bolus dose & frequency before titration | MAR (adherence surrogate) |
| 🟣 Wean schedule adherence | MAR rate-change cadence |
| 🟡 Scoring frequency (FLACC, SBS, WAT-1, CAP-D) | Retrospective flowsheet |

**📈 Outcome — is the aim moving?**
| Measure | Source |
|---|---|
| 🟣 Daily MME per patient-day | SQL (opioid converter) |
| 🟣 Daily benzo ME per patient-day | SQL (midaz equivalents) |
| 🟣 Dexmedetomidine + clonidine exposure (mcg/kg/day) | SQL |
| 🟣 IV/enteral overlap hours | Encounter-level |
| 🟣 Ventilator days, CICU LOS | Encounter-level |

**🛡️ Balancing — are we causing harm?**
| Measure | Source |
|---|---|
| 🟣 Unplanned extubations / line removals / arrests | Safety event flag |
| 🟡 WAT-1 ≥ 3 post-wean (withdrawal) | Retrospective flowsheet |
| 🟡 CAP-D ≥ 9 (delirium) | Retrospective flowsheet |
| 🟡 Time at goal FLACC/SBS | Retrospective flowsheet |
| 🟡 Staff satisfaction & burden | Pulse survey (MS Forms) |

> 💡 In plain terms: **Process** = are we doing it, **Outcome** = is it working, **Balancing** = is it safe.

---

## 🩺 The nursing role

Nurses are at the heart of how this approach works. A few things make the biggest difference:
- **Assess** sedation and pain scores **every 4 hours,** and **reassess 30 min** after any intervention.
- **Review PRN counts at handoff,** and bring them to **morning and night rounds** so the team has the full picture.
- **Escalate the drip** when PRNs add up: **>3 non-procedural PRNs in 6h** or **>6 in 12h** → increase per the pathway's increments.
- **Flag readiness to wean:** no non-procedural PRNs in the prior **12h** with stable hemodynamics and adequate scores.

---

## 🧭 How to use the guideline page

The [live guideline](https://rohinmoza.github.io/neonatal-sedation-guideline/) is tab-based. Three steps:

**1. Pick your pathway (top tabs).**
- **[Pre-Surgery / Non-Surgical](https://rohinmoza.github.io/neonatal-sedation-guideline/#pre)**: intubated neonates before cardiac surgery, plus non-surgical patients.
- **[Post-Surgery](https://rohinmoza.github.io/neonatal-sedation-guideline/#post)**: intubated neonates after cardiac surgery.
- **[IV → Enteral Bridge](https://rohinmoza.github.io/neonatal-sedation-guideline/#bridge)**: transitioning off the IV drips (dex → clonidine, IV → enteral opioid).
- **[Dosing Reference](https://rohinmoza.github.io/neonatal-sedation-guideline/#dosing)**: the full dose/titration/range table, all in one place.

**2. Confirm the patient fits (Scope tab).**
Inside Pre- and Post-Surgery, the first sub-tab is **Scope**. Start here to check inclusion/exclusion before anything else.
- **Included:** intubated neonates < 30 days (pre- or post-cardiac surgery; non-surgical for the Pre pathway).
- **Excluded:** paralyzed (continuous NMB), ECMO, end-of-life care, or pre-existing tolerance needing an individualized plan. If a patient hits an exclusion, flag it. This isn't the right tool.

**3. Work the sub-tabs left to right.** They follow the patient's course:
**Scope** → **Starting Regimen** → **Escalation** (the nurse-driven part) → **Comfort Weaning**.

> 💡 Tip: links jump straight to a tab, so bookmark **#post** or **#dosing**. On a phone, the tabs and dosing table scroll sideways.

---

## 📱 Save it like an app (iPhone & Android)

Add the [live guideline](https://rohinmoza.github.io/neonatal-sedation-guideline/) to your home screen for one-tap access. No app store, no download.

**iPhone / iPad (Safari):** Open in **Safari** → tap **Share** (square with up arrow) → **Add to Home Screen** → **Add**. *(Won't work in Chrome on iOS.)*

**Android (Chrome):** Open in **Chrome** → tap **⋮** (top right) → **Add to Home screen** → **Add**.

It then launches from your home screen like any other app. 🚀

> 💡 Needs internet to load the first time. It's a shortcut, not a true offline app.

---

## 💬 We want your feedback

Two role-specific forms. Use the one that matches your role. Both anonymous, takes a couple of minutes.

- **👉 [Nursing Feedback Form](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=xex6ojCUf0WAt5P4e4-ipZLR9lAnycNMjZ8FFj0ik7NUQ0pUNVRYUzk0SFAyVUJFVkdEVU5SRElGUi4u)**: for CICU nursing staff. Bedside experience, escalation steps, calculations, anything unclear.
- **👉 [Provider Feedback Form (APPs, Fellows, Attendings)](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=xex6ojCUf0WAt5P4e4-ipZLR9lAnycNMjZ8FFj0ik7NUNlYwN0lTN0lUNE43RlZGMlM3T1I3NFI4NS4u)**: clinical decision-making, escalation logic, dosing, weaning.

---

## 🆕 What's new

For minor edits and full history, see the [Changelog](Changelog).

| Date | Update | Page |
|---|---|---|
| 2026-05-27 | _Added quick-start guide, nursing role, navigation tips, and Data Highlights._ | [Home](Home) |

---

## 📊 Data Highlights: Why Our Guideline Looks Like This

Real numbers from our center, showing the *why* behind how the guideline is built. 👇

### 💉 Same "opioid," very different exposure
Different potencies plus how we dosed them meant exposure varied a lot by agent:
- **Fentanyl:** ≈ 2.4× morphine-equivalent exposure
- **Dilaudid:** ≈ 1.4× morphine-equivalent exposure

> **Takeaway:** the agent you pick sets the dose. In our hands, morphine meant the least opioid exposure, and it's the best studied in neonates. That's why the guideline standardizes on it.

### 📈 The long-stay group keeps climbing
For patients who stay opioid-exposed, the dose doesn't plateau. It climbs steadily through **POD 16.** 😮‍💨

> **Takeaway:** tolerance compounds. Wean proactively, not late.

### 🌉 The IV-to-PO overlap is running too long
Right now, patients stay on IV *and* enteral agents together longer than they need to:
- **Dex → clonidine:** ~**8–14 days** of overlap before dex fully stops
- **IV → enteral opioids:** ~**5–6 days** of overlap
- **Avg starting clonidine:** **2.2 mcg/kg/dose**

> **Takeaway:** that overlap is too long, and every extra day adds exposure. That's why the guideline says to start the bridge **only if you expect the IV drip off within 48–72h.**

### 🤯 Plot twist: busy OR days ≠ more sedation
You'd expect a packed surgical schedule to mean more sedation. It doesn't. Exposure is **not related to daily surgical volume.**

> **Takeaway:** sedation load tracks patient factors, not unit busyness. That's exactly why standardizing works.

*Figures from our center's data. Clinical decisions follow the [published guideline](https://rohinmoza.github.io/neonatal-sedation-guideline/), so treat this as the "why," not the "what."*

---

## Sections

- **[Meeting Notes](Meeting-Notes)**: what we've discussed, dated chronologically
- **[Decision Log](Decision-Log)**: record of group decisions and the reasoning behind them
- **[Evidence Library](Evidence-Library)**: references that informed the guideline
- **[FAQ / Clinical Pearls](FAQ-Clinical-Pearls)**: bedside clarifications that don't change the guideline itself
- **[Training Materials](Training-Materials)**: onboarding and case-based teaching
- **[Changelog](Changelog)**: full version history of the live guideline

## About this wiki

- **Current guideline version:** **v1.0**. See [live site](https://rohinmoza.github.io/neonatal-sedation-guideline/) for full content.
- **Primary editor:** Rohin Moza
- **Backup editor(s):** _TBD, fill in before launch_
- **Updates:** Posted to "What's new" when significant; major decisions also in the [Decision Log](Decision-Log).
- **Bedside questions and feedback:** Use the [Nursing](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=xex6ojCUf0WAt5P4e4-ipZLR9lAnycNMjZ8FFj0ik7NUQ0pUNVRYUzk0SFAyVUJFVkdEVU5SRElGUi4u) or [Provider](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=xex6ojCUf0WAt5P4e4-ipZLR9lAnycNMjZ8FFj0ik7NUNlYwN0lTN0lUNE43RlZGMlM3T1I3NFI4NS4u) feedback forms above.