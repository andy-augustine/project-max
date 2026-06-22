# PROJECT MAX — COLLABORATION PACKET README

Welcome to the **Project Max Collaboration Packet**. This directory hosts the structured files necessary to coordinate a multi-agent AI research pipeline (enlisting Claude Code, ChatGPT, and Gemini/Spark) to develop, evaluate, and detail experimental treatment options for Max, a 2-year-old Bullmastiff diagnosed with suggestive large cell lymphoma.

This packet is inspired by the open-source precision medicine methodology utilized in the case of Rosie, a dog treated with a personalized cancer vaccine ([The Scientist](https://www.the-scientist.com/chatgpt-and-alphafold-help-design-personalized-vaccine-for-dog-with-cancer-74227)).

---

## 1. Directory of Packet Files

This folder contains a unified suite of documents designed to facilitate seamless cross-model reasoning and execution:

*   **00_README.md** (This Document): The central guide and roadmap for the collaboration packet.
*   **01_PROMPT_Claude_Code.md**: The initialization role-play and system instructions for Agent Alpha (Claude Code) to set up technical and file-based pipelines.
*   **02_PROMPT_Gemini.md**: The system and role-play instructions for Agent Gamma (Gemini/Spark) to act as the Workspace Coordinator and synthesis engine.
*   **03_Rosie_AI_mRNA_Case_Research.md**: A comprehensive reference brief detailing the exact genomic and bio-informatics steps taken in the Rosie mRNA vaccine case.
*   **04_Max_Oncology_Brief_2026-06-22.md**: A clinical brief synthesizing Max's diagnosis, cytological results, and therapeutic hypotheses (updated with Purdue comparative oncology insights).
*   **05_Max_Case_Facts.yaml**: A structured metadata file formatted in YAML containing Max's exact diagnostic facts, enabling programmatic ingestion by Claude Code.
*   **06_Oncology_Visit_One_Page.md**: A concise, professional one-page summary designed to be printed and shared directly with Max's veterinary oncology team during their first visit.

---

## 2. Tri-Agent Consensus Protocol (TACP) Operations

This project utilizes three distinct AI models operating as a cohesive research team, coordinated by Andy (the Facilitator):

1.  **Agent Alpha (Claude Code)**: Handles local system scripts, data parsers for genomic sequencing, and verifies technical feasibility.
2.  **Agent Beta (ChatGPT Pro/Max)**: Searches biological and medical literature, mines clinical trial databases, and synthesizes small-molecule/drug-repurposing candidates.
3.  **Agent Gamma (Gemini/Spark)**: Automatically maintains these Google Workspace files, cross-references internal files, and drafts consensus summaries for the vet team.

### The Execution Loop:
1.  **Assign**: Facilitator posts tasks in the Master Workspace Queue.
2.  **Research**: Alpha, Beta, and Gamma execute the task and record individual findings.
3.  **Red-Team**: Each model reviews the others' logs, looking for logical flaws, dosing errors, or physiological contradictions.
4.  **Consensus**: Models refine findings based on feedback to produce a unified treatment proposal.

---

## 3. Strict Safety & Ethical Boundaries
*   **Veterinary Authority**: All AI-generated protocols, drug-repurposing lists, and genomic targets are strictly experimental hypotheses. Under no circumstances should any treatment be administered without the direct prescription, oversight, and approval of Max's veterinary oncology team.
*   **Evidence-Based Medicine**: Every proposed therapeutic pathway must be cited with Peer-Reviewed Literature. Speculative or anecdotal claims must be explicitly marked as such.
