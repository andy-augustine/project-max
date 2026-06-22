# Can the "Rosie" AlphaFold / mRNA-Vaccine Path Work With Vidium or FidoCure Data?

*Assessment by Agent Alpha, 2026-06-22. Short answer: **the genomic panels are
the wrong input for that path, and lymphoma is a harder target than Rosie's
cancer was.** Details below.*

---

## 1. What the Rosie pipeline actually required

From the case study ([`rosie_mrna_case.md`](rosie_mrna_case.md)):

1. **Whole-genome sequencing of tumor *and* matched healthy tissue**
   (tumor–normal), producing raw FASTQ — at an academic core (Ramaciotti
   Centre, ~$3,000 AUD).
2. Genome-wide **somatic** mutation calling (tumor vs. the dog's own normal).
3. Identification of mutation(s) producing altered amino-acid sequences —
   in Rosie's case a clean driver: **c-KIT** (mast cell tumor).
4. **AlphaFold** structural modeling of the *mutated* protein to locate
   exposed neoantigen sites.
5. mRNA construct encoding those neoantigens, synthesized by an academic RNA lab.

The load-bearing input is step 1: **broad, genome-wide, tumor-vs-normal
sequencing** that catches the tumor's *private* mutations — most of which are
**not** in any cancer-gene list.

## 2. What Vidium / FidoCure actually give you

| | Vidium SearchLight DNA | FidoCure | Rosie's input |
|---|---|---|---|
| Method | Targeted panel | Targeted panel | Whole-genome (tumor + normal) |
| Genes covered | **120** | **~56** | ~all (~20k genes) |
| Matched normal? | No (tumor-only annotation) | No | **Yes** |
| Goal | Match *known* mutations → targeted drugs | Same | Discover *novel/private* neoantigens |

Both are **clinical decision panels** designed to find *known, actionable*
mutations and map them to *targeted drugs*. They are **not** neoantigen-
discovery tools.

## 3. So — is the AlphaFold path viable with that data?

- **Not as a vaccine-discovery pipeline.** A 56–120 gene panel covers <1% of
  the genome and by design only reports *recurrent, known* cancer genes. The
  *private passenger* mutations that personalized neoantigen vaccines target
  live mostly **outside** that list, so a panel will miss the very mutations
  Rosie's approach depended on. You also lose the matched-normal comparison
  that distinguishes true somatic neoantigens from Max's inherited variants.
- **A narrow structural step is technically possible.** *If* a panel returns a
  specific missense mutation (e.g., a *TP53* substitution), you could feed that
  mutated protein sequence into AlphaFold and model it. That's a legitimate,
  small piece of structural biology — but it's a single known protein, not a
  personalized neoantigen repertoire, and it would more likely inform
  *understanding* than yield a vaccine.
- **AlphaFold itself is not the bottleneck and is not tumor-type-specific.**
  AlphaFold predicts a 3-D structure from any amino-acid sequence (canine or
  human, lymphoma or solid tumor). The question is never "does AlphaFold work
  for lymphoma" — it's "do you have a meaningful, tumor-specific mutated target
  worth modeling." With panel data for lymphoma, usually you do not.
- **Reality check on AlphaFold's role even in Rosie:** neoantigen *selection*
  is primarily a **sequence + MHC-binding** prediction problem, not a structure
  problem. AlphaFold added visualization/QC; it was not the scientific crux.
  The framing in the original packet over-weights it.

## 4. Lymphoma vs. solid tumor — why Max is a harder case than Rosie

- Rosie had a **mast cell tumor with a clean single driver (c-KIT)** — close to
  a best-case scenario for "model the driver → target it."
- Canine **large-cell lymphoma** is driven more by **copy-number / chromosomal
  changes** and a handful of recurrent genes (*TRAF3*, *POT1*, *TP53*, NF-κB
  pathway) than by one tidy druggable hotspot. There is usually **no single
  clean neoantigen** to build a vaccine around.
- Lymphoma is also **highly chemo-responsive**, so the immediate, evidence-based
  win is CHOP — not an experimental construct. (Note Rosie pursued the vaccine
  only *after* standard treatments failed.)

## 5. What you would actually need to replicate Rosie (if you choose to)

1. **Fresh-frozen tumor + matched-normal blood**, collected **before** therapy
   shrinks the node (this is why banking a sample now matters).
2. **Whole-genome or whole-exome + RNA-seq, tumor–normal**, at an academic
   genomics core (not a clinical panel).
3. Neoantigen prediction (somatic variant → expressed peptide → **DLA/MHC**
   binding; canine MHC tooling is limited).
4. *Optional* AlphaFold structural QC of candidate neoantigens.
5. An academic **RNA lab** willing to synthesize a compassionate-use construct,
   with the oncologist's coordination.

## 6. Bottom line / recommendation

- **Do not buy Vidium/FidoCure expecting to feed the AlphaFold vaccine path** —
  wrong data type. Buy them (later, likely at relapse) for their actual purpose:
  **matching the tumor's mutations to targeted/rescue drugs.**
- **If the vaccine path is a serious goal**, the only thing that must happen
  *now* is **banking fresh material** (frozen tumor + EDTA blood). The
  sequencing/modeling can wait.
- Be clear-eyed: even done correctly, the personalized-vaccine route is **n-of-1,
  experimental, and unproven** (the Rosie response was uncontrolled). It is an
  option to *preserve cheaply*, not a plan to bank on. CHOP is the plan.
