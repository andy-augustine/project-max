# Project Max — Status

**Last updated:** 2026-06-22 (by Agent Alpha / Claude Code)
**Patient:** Max Augustine — ~3 yo (DOB 2023-04-01) male neutered Bullmastiff, ~100 lb, black & brindle.

---

## 1. Current clinical state

- **Diagnosis:** cytologically *suggestive of large-cell lymphoma* (Left
  lymph-node FNA, 2026-06-18, Foothills Animal Clinic / Zoetis Dx). High
  cellularity; small lymphocytes rare, intermediate marked, large moderate.
- **Immunophenotype (B vs T): NOT YET KNOWN** — this is the single most
  important pending result. It drives prognosis and protocol.
- **Referral oncologist:** Upstate Vet Emergency + Specialty Care (Greenville, SC).
- **First oncology visit:** 2026-06-22.

## 2. Decisions made at the 2026-06-22 visit

- ✅ **Started L-asparaginase (Elspar) today** ("the enzyme"). Smart sequencing:
  it begins cytoreduction **without** the steroid-monotherapy "resistance trap,"
  buying time to get results and plan full CHOP.
- ✅ **Holding prednisone** until the full CHOP plan starts (correct).
- ✅ **Diagnostics sent today:** exam, bloodwork (CBC/chem), cytology,
  **flow cytometry (immunophenotyping)**.
- 🟡 **ImpriMed Personalized Prediction Profile** (~$1,000) ordered — *pending
  confirmation the clinic has in-date live-cell media tubes*. This is a
  **functional drug-response** test on Max's live cells (now-or-never timing).
- ➡️ **Next visit:** prednisone + full **CHOP** protocol.

## 3. Next steps

1. **Get the flow-cytometry / ImpriMed results** → confirm B vs T, get the
   drug-response ranking.
2. **Before doxorubicin:** ask about a **baseline echocardiogram** (giant
   breed; doxorubicin is cumulatively cardiotoxic).
3. **Cheap, now-or-never insurance (optional):** ask the clinic to bank **~5–6
   extra unstained FNA slides** (dry, away from formalin). These let you run a
   **Vidium SearchLight DNA** panel later *without surgery* if you ever want
   genomic/targeted data — no decision needed today.
4. **Ask about ionized calcium** (hypercalcemia → suggests T-cell, needs its
   own management).
5. **Confirm you're not double-paying for immunophenotype** (ImpriMed includes
   B/T typing; the separate "flow cytometry" line may also be billed).
6. **Trials:** revisit **at relapse**, ideally close to home (**NC State**,
   **UGA**). The Purdue trials are first-line, treatment-naïve, *and on-site in
   Indiana* — starting therapy today closes that door (see corrections).

## 4. Open questions

- **B-cell or T-cell?** (gates everything)
- Which **CHOP protocol** (e.g., UW-Madison 19/25-week) and expected outcome for
  Max's phenotype?
- By using **asparaginase up front**, are we spending a future *rescue* option,
  or is the oncologist comfortable that's not a concern?
- Do the owners want to **preserve the genomic / experimental-vaccine option**
  (→ bank frozen tumor + EDTA blood now), or treat that as out of scope?
- Stage/substage after staging work-up (rads, abdominal US, ± marrow)?

## 5. Corrections to the original collaboration packet (technical audit)

These errors were in the initial packet and should not propagate:

| Claim in packet | Correction |
|---|---|
| *c-KIT* is a lymphoma target (in case-facts + brief) | c-KIT/Palladia is a **mast-cell-tumor** driver, not a lymphoma driver. (Rosie's cancer *was* mast cell — a different disease.) |
| Target **CD20** like human anti-CD20 therapy | CD20 is a B-cell *marker*, not a mutated driver; rituximab does **not** bind canine CD20 effectively. |
| "CHOP cures 30–40% of humans but <1–2% of dogs" | Misleading framing. Dogs get **~80–90% remission, ~12-mo median survival (B-cell)** with CHOP; "cure" is the wrong metric. |
| Purdue **same-day CHOP** trial as an after-remission option | Purdue lymphoma trials are **first-line, treatment-naïve, and treated on-site at Purdue (IN)**. Not an "after first remission" add-on. |
| Vidium/FidoCure data could feed the **AlphaFold vaccine** path | They are 56–120 gene **targeted panels**, not whole-genome tumor-normal sequencing. Wrong input for neoantigen discovery — see [`alphafold_vaccine_path_assessment.md`](../research/alphafold_vaccine_path_assessment.md). |

## 6. Architecture note (multi-agent coordination)

The three AIs share **no** memory or filesystem. ChatGPT/Gemini cannot push
here; only Agent Alpha (Claude Code) has GitHub write access. Because the repo
is **public**, the other agents can *read* any file via its raw URL (see the
README) — but the human (Andy) remains the integration bus for anything written
by Beta/Gamma. Treat **this repo as the single source of truth**; treat the
[`case/max_case_facts.yaml`](../case/max_case_facts.yaml) file as the canonical
structured record.

---

## Pointers

- Patient facts → [`../case/max_case_facts.yaml`](../case/max_case_facts.yaml)
- Clinical brief → [`../case/oncology_brief_2026-06-22.md`](../case/oncology_brief_2026-06-22.md)
- Vet handout → [`../case/oncology_visit_one_pager.md`](../case/oncology_visit_one_pager.md)
- Test comparison → [`../research/diagnostics_vendors.md`](../research/diagnostics_vendors.md)
- Vaccine-path assessment → [`../research/alphafold_vaccine_path_assessment.md`](../research/alphafold_vaccine_path_assessment.md)
