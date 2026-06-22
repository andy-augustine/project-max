# Canine Lymphoma Diagnostics — Vendor / Test Comparison

*Compiled 2026-06-22 by Agent Alpha. Sources linked inline. This compares the
specialized tests relevant to Max so the team understands what each one does,
what sample it needs, and when it's useful. Many are complementary, not
competing.*

---

## TL;DR

| Test | Category | Core question it answers | Sample | Needs live cells? | Turnaround | Best timing |
|------|----------|--------------------------|--------|-------------------|------------|-------------|
| **ImpriMed** (Personalized Prediction Profile) | **Functional** drug-response assay + AI | "Which chemo drugs will *Max's own* cells respond to?" | Aggressive FNA into proprietary media tubes (~10M cells) + 2 mL EDTA blood | **Yes (live)** | ~1 week | **Now — pre-treatment, naïve cells** |
| **CSU Clinical Hematopathology** (flow cytometry + PARR) | Immunophenotype / clonality | "Is it B-cell or T-cell? Clonal?" | Fresh FNA suspension and/or blood; PARR on slides | Yes for flow | Days | Now (before steroids) |
| **Vidium SearchLight DNA** | **Genomic** panel (120 genes) | "What cancer-gene mutations are present, and which *targeted* drugs match?" | FNA slides (≥5 unstained), FFPE, or fresh-frozen | **No** (DNA) | ~9–12 days | Anytime; can bank slides now, run later |
| **FidoCure** | **Genomic** panel (56 genes) + platform | Same genus as Vidium (mutation → targeted-drug matching) | FFPE | No (DNA) | ~2–3 weeks | Anytime |

**Key distinction the team should internalize:** *functional* tests
(ImpriMed) tell you which **chemotherapy** drugs work on the living tumor;
*genomic* panels (Vidium, FidoCure) tell you which **mutations** the tumor
carries and which **targeted/precision** drugs those mutations suggest. They
answer different questions. Buying one does **not** give you the other.

---

## 1. ImpriMed — Personalized Prediction Profile (functional)

- **What it is:** a robotic *ex vivo* drug-sensitivity assay. Max's live
  lymphoma cells are exposed to **13 drugs** used in canine lymphoma/leukemia —
  L-asparaginase, vincristine, vinblastine, doxorubicin, mitoxantrone,
  rabacfosadine (Tanovea), chlorambucil, mechlorethamine, lomustine,
  prednisolone, mafosfamide, melphalan, dexamethasone — and the response is
  measured and combined with an AI model.
  ([ImpriMed](https://www.imprimedicine.com/drug-response-predictions))
- **Also includes** flow-cytometry immunophenotyping (B vs T) and offers PARR.
- **Sample:** ~10 million **live** cells → ~2 aggressive FNA passes into
  **proprietary refrigerated media tubes** (not frozen) + 2 mL EDTA blood.
  ([sample prep](https://www.imprimedicine.com/help-center-category/sample-prep))
- **Why timing matters:** it needs **live, treatment-naïve** cells. Once
  chemo shrinks the node, you can't repeat it cleanly. **This is a now-or-never,
  pre-treatment test** — which is exactly why it was ordered at Max's first
  visit. ("Checking for the media" = confirming an in-date kit is on hand.)
- **Output use:** helps the oncologist **choose / sequence the chemo drugs**.
- **Status for Max:** ordered at the 2026-06-22 visit (~$1,000), pending media
  availability.

## 2. CSU Clinical Hematopathology Lab (immunophenotyping)

- **What it is:** the national reference lab for canine lymphoma/leukemia
  immunophenotyping (flow cytometry) and **PARR** clonality testing, led by
  Dr. Anne Avery. ([CSU CHL](https://vetmedbiosci.colostate.edu/chl/))
- **Answers the single most prognostically important question: B-cell vs
  T-cell.** B-cell generally responds better to CHOP; T-cell often needs
  modified protocols and carries a worse prognosis.
- Often the "flow cytometry" line on a specialty-hospital estimate is sent
  here. **Note:** ImpriMed *also* provides immunophenotype — confirm you are
  not paying for B/T typing twice.

## 3. Vidium SearchLight DNA (genomic panel)

- **What it is:** a targeted next-gen sequencing panel — **SearchLight DNA v1.2
  covers 120 cancer genes (~505 kbp)** — reporting mutations annotated with
  diagnostic, prognostic, and **targeted-therapy** associations. Covers
  lymphoma among many cancer types.
  ([Vidium](https://vidiumah.com/searchlight-dna/),
  [JAVMA 2023](https://avmajournals.avma.org/view/journals/javma/261/5/javma.22.11.0489.xml))
- **Sample (no surgery):** **≥5 unstained FNA slides** + 1 stained, OR FFPE, OR
  fresh-frozen. Report in ~9–12 days.
- **Why this matters for Max:** because it runs on **FNA slides**, you can
  *bank a few extra unstained slides today* (kept dry, away from formalin) and
  decide later whether to run the panel — no surgery, no commitment now.

## 4. FidoCure (genomic panel + platform)

- **What it is:** targeted NGS panel (reported as **~56 genes**) mapping tumor
  mutations to targeted-drug options, with a treatment database and report to
  your vet (~2–3 weeks). Runs on **FFPE**.
  ([DogCancer.com overview](https://www.dogcancer.com/articles/diagnosis-and-medical-procedures/genomic-tumor-testing-for-dogs/))
- Historically oriented toward solid tumors; does include hematologic cases,
  but see the lymphoma caveat below.

---

## Important caveats for *lymphoma specifically*

1. **Targeted panels ≠ whole-genome sequencing.** Vidium (120 genes) and
   FidoCure (56 genes) sequence a fixed list of known cancer genes. They are
   **not** the genome-wide tumor-vs-normal sequencing used to discover a
   tumor's unique neoantigens (see
   [`alphafold_vaccine_path_assessment.md`](alphafold_vaccine_path_assessment.md)).
2. **Lower actionable yield in lymphoma.** Large-cell lymphoma is driven more
   by chromosomal/copy-number changes and a handful of recurrent genes (e.g.,
   *TRAF3*, *POT1*, *TP53*) than by a single clean druggable hotspot. Genomic
   panels tend to return fewer directly "actionable" targeted-drug hits in
   lymphoma than in some solid tumors — and lymphoma is highly **chemo**-
   responsive, so the functional (ImpriMed) data is usually the more
   first-line-actionable result. Genomic panels are most valuable **at
   relapse**, when standard chemo options are running out.
3. **c-KIT is a mast-cell-tumor marker, not a lymphoma driver.** Do not expect
   *KIT* findings to drive Max's lymphoma therapy (this was an error carried in
   the original packet — see PROJECT_STATUS corrections).
4. **CD20 in dogs.** CD20 is a B-cell *surface marker*, not a recurrently
   mutated oncogene, and human anti-CD20 antibodies (rituximab) do **not** bind
   canine CD20 effectively — so "target CD20" does not translate from human
   therapy the way the packet implied.
