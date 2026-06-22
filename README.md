# Project Max

Multi-agent AI research workspace supporting the care of **Max Augustine**, a
~3-year-old male neutered Bullmastiff with cytologically suggestive large-cell
lymphoma (diagnosed 2026-06-18, Left lymph-node FNA).

> ⚠️ **Medical disclaimer.** Everything in this repo is decision-support and
> hypothesis-generation for Max's owners and veterinary team. It is **not**
> veterinary advice and changes nothing about the fact that Max's oncology
> team has final authority. Standard-of-care chemotherapy (CHOP) is the
> validated treatment; all genomic / vaccine / targeted ideas here are
> experimental and secondary.

---

## 1. Repository map

```
README.md                  ← you are here (index + how agents read this repo)
docs/
  status/
    PROJECT_STATUS.md       ← CURRENT STATE, next steps, open questions  ⭐ start here
  case/
    max_case_facts.yaml     ← structured patient + diagnostic facts (source of truth)
    oncology_brief_2026-06-22.md   ← clinical brief / therapeutic hypotheses
    oncology_visit_one_pager.md    ← printable handout for the vet team
  research/
    diagnostics_vendors.md          ← ImpriMed vs Vidium vs FidoCure vs CSU (test comparison)
    alphafold_vaccine_path_assessment.md  ← can the "Rosie" mRNA/AlphaFold path work here?
    rosie_mrna_case.md              ← reference: the Rosie AI-vaccine case study
  prompts/
    01_agent_alpha_claude_code.md   ← role prompt: Agent Alpha (Claude Code)
    02_agent_gamma_gemini.md        ← role prompt: Agent Gamma (Gemini)
```

**If you only read one file, read [`docs/status/PROJECT_STATUS.md`](docs/status/PROJECT_STATUS.md).**

---

## 2. How the AI agents read this repo (no GitHub tools needed)

This repository is **public**, so any agent with web access (ChatGPT, Gemini,
etc.) can read these files directly from a URL — no GitHub login or API tools
required. Two things to know:

1. The **default branch is `claude/zen-bell-1mwauw`** (not `main`). URLs must
   reference that branch.
2. Hand the other agents the **raw** URL of a file (plain text, easiest to
   ingest), e.g.:

```
https://raw.githubusercontent.com/andy-augustine/project-max/claude/zen-bell-1mwauw/docs/status/PROJECT_STATUS.md
```

The human-readable version is at:

```
https://github.com/andy-augustine/project-max/blob/claude/zen-bell-1mwauw/docs/status/PROJECT_STATUS.md
```

**Caveats:** browser-based assistants fetch public pages with varying
reliability and may cache an old copy — if a file looks stale, paste the raw
URL again or paste the contents directly. They can **read** but cannot **write**
here; only an agent with GitHub credentials (currently Agent Alpha / Claude
Code) commits changes.

---

## 3. Privacy note

This repo is **public on the internet**. It currently contains Max's medical
details, his owner's name, and the treating clinics. It deliberately **does
not** contain home address, phone numbers, or the signed consent form. If you
do not want Max's case public, switch the repo to private in GitHub settings —
the other agents would then need pasted contents or GitHub credentials to read
it.

---

## 4. The three agents (Tri-Agent Consensus Protocol)

| Agent | Model | Role |
|-------|-------|------|
| **Alpha** | Claude Code | Repo source-of-truth, scripts/parsers, technical audit, web/literature verification, GitHub commits |
| **Beta**  | ChatGPT | Literature mining, drug-repurposing, clinical synthesis |
| **Gamma** | Gemini  | Document drafting, cross-referencing, vet-brief compilation |

Facilitator: Andy Augustine (the human integration bus — see PROJECT_STATUS for
why that role is unavoidable across three sandboxed models).
