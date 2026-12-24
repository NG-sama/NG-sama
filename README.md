# Nikhil Gnanavel

**Agentic AI · Agent trust · Regulated environments**  
Senior Manager @ RBC · Toronto · [ng-sama.github.io](https://ng-sama.github.io/)

I build AI products for places where a wrong answer costs something: finance, healthcare, and the tools developers use every day. Models are rarely the hard part. The hard part is deciding what an agent may do alone, proving who authorized it, and putting a person at the points that matter.

---

## What I build

<table>
<tr>
<td width="33%" valign="top">

### Agentic AI systems
MCP servers, retrieval over structured data, and agents that draft work for a person to review.

**Stack:** Python · TypeScript · MCP · LangChain · SQL

</td>
<td width="33%" valign="top">

### Agent trust
Identity for each agent, short-lived access, limits the agent cannot talk its way past, and logs that show who did what.

**Domain:** DPoP · Audit logs · Human approval

</td>
<td width="33%" valign="top">

### Life sciences × data
Tools for genomic and public health data, built on a biotech degree, a molecular biology M.Sc. and 14 months in clinical research operations.

**Domain:** Genomics · Clinical ops · HIPAA

</td>
</tr>
</table>

---

## Case studies

### 1. Who authorized this payment? · [aaif_ap2_demo](https://github.com/NG-sama/aaif_ap2_demo)

**Problem.** Many agents reach their tools with a static API key. Anyone who copies the key can spend with it, and the audit log cannot tell the agent from the thief.

**Approach.** One MCP payments server that runs in two modes, so the difference is visible. The first mode accepts a static key. The second issues short-lived tokens bound to the agent's own key and asks for a fresh signed proof on every request (DPoP, RFC 9449).

**Decisions and trade-offs**
- Enforcement sits in the web layer, in front of MCP. Both modes share one path, and no tool can skip the check.
- I wrote the token and proof handling on top of a standard cryptography library instead of using a ready-made JWT package. It is more code, but every step can be read and audited.
- It is a reference implementation, not a product. The [threat model](https://github.com/NG-sama/aaif_ap2_demo/blob/main/docs/threat-model.md) lists what it leaves out, including client authentication, TLS and separate user and agent keys.

**Evidence.** Five runnable scenarios. The copied static key moves money. The stolen token, the replayed proof and the expired token are all refused. 20 tests cover the tokens and proofs, including a known answer from the RFC.

### 2. Giving agents taste on a budget · [magpie-mcp](https://github.com/NG-sama/magpie-mcp) · [live demo](https://ng-sama.github.io/magpie-mcp/demo/)

**Problem.** Coding agents produce generic interfaces. Loading a whole design system into the context is expensive, and most of it does not apply to the task.

**Approach.** An MCP server that takes a design brief and returns the styles, palettes, components and rules that fit. Agents get short cards first and ask for detail only when they need it. Every answer has a token budget, and every call is logged.

**Decisions and trade-offs**
- Routing uses fixed rules, not a model. It misses synonyms, but the same brief always gives the same answer, so a test can check it.
- I improved it by watching real agents fail. One run guessed an import path that did not exist, so search results now show the path. Another wrote API calls from memory, so the server now returns the real type signatures.
- The failed runs stay in the demo, next to the ones that worked.

**Evidence.** About 744 tokens per brief, against about 10,082 to read the full catalog. The right entry is in the top 3 for all 23 test briefs. These are early numbers: token counts are estimates, and the labels are a draft that needs an independent author. 51 tests, including one that starts the real server.

### 3. From DNA sequence to usable data · [Seq2Feature](https://github.com/NG-sama/Seq2Feature)

**Problem.** Plasmid sequences are long strings of letters. A model needs to know which features they contain.

**Approach.** A Python pipeline that annotates each sequence against public databases (SnapGene, FPbase, Swiss-Prot) and writes one feature table per plasmid. It extends [pLannotate](https://github.com/mmcguffi/pLannotate) from the Barrick Lab and adds batch processing, instead of rebuilding a proven annotator.

### 4. How long is the wait, and where? · [CIHI_Knee_Hip_wait](https://github.com/NG-sama/CIHI_Knee_Hip_wait)

**Problem.** Canada publishes wait times for priority surgeries in large workbooks. It is hard to see how one province compares with another, or whether it is improving.

**Approach.** A Streamlit app that turns the CIHI tables into four views per procedure: share of patients treated within the benchmark, median wait, 90th percentile wait, and volume. The 90th percentile is there on purpose, because a median hides the people who wait longest.

---

## What I built, and what each one taught me

| Year | Project | What I learned |
|---|---|---|
| 2026 | [Magpie MCP](https://github.com/NG-sama/magpie-mcp) | Agents, MCP and giving agents taste |
| 2026 | **Private experiments:** clinical trial visit scheduling, a sandboxed agent that drafts bug fixes for human review, AI reviewers that judge web pages for taste, a secure MCP gateway for a trading API, and OCR pipelines for documents | Human-in-the-loop agent design, testing agents end to end, and building safely around real data |
| 2025 | [CIHI Knee & Hip Wait Times](https://github.com/NG-sama/CIHI_Knee_Hip_wait) | Public health data analysis and deploying a Streamlit app |
| 2025 | **Private experiments:** LLM classification of personal finance data with embeddings and vector search, plus small automation tools for friends and community events | Embeddings and LLMs on messy real-world data, and shipping tools people actually use |
| 2024 | **Nucleus Segmentation:** annotates nuclei in H&E-stained histology images with Detectron2 and YOLOv8 | YOLO and image segmentation for ML |
| 2024 | [Seq2Feature](https://github.com/NG-sama/Seq2Feature) | Web scraping and biotech data engineering |
| 2024 | [Buildspace Bodhi](https://github.com/NG-sama/Buildspace_Bodhi): an AI content generator from my buildspace days, built with Streamlit, LangChain, GPT-4 and Mistral | RAG and LLM apps, and shipping in public |

---

## How I work

- **Agents prepare, people approve.** An agent does the legwork, shows its reasoning and says what it could not check. A person approves anything that matters.
- **Every caller has an identity.** My private tools follow the same rule as the payments demo: each agent gets its own key, short-lived access and a line in the audit log.
- **Limits live in the system, not the prompt.** If an agent must not do something, it should not have the access to do it.
- **Set the pass mark first.** Success and failure criteria are fixed before the results come in.
- **Safe is not enough.** People also have to want to use it. Good defaults and careful details are part of the job.

---

## Background

| | |
|---|---|
| **Now** | Senior Manager, RBC |
| **Before** | CellCarta Biosciences: Lead Scientist, then Global Operations Analyst · DigitalDx Ventures: Venture Analyst · Independent advisor to biotech teams and startups |
| **Education** | M.Sc. Molecular Biology, Université de Montréal · B.Tech Biotechnology, IIT Guwahati |
| **Published** | [Neuroimmune/Hematopoietic Axis Regulation by HMGB1 and Tachykinin Peptides](https://www.jimmunol.org/content/204/4_Supplement/127.5), *Journal of Immunology*, 2020 |

I started in a lab, where a result only counts if someone else can trace how you got it. I hold AI systems to the same standard.

---

## Connect

I like talking with people who build agent trust, human-in-the-loop products, or AI for finance and healthcare. A line or two on what you are working on is the best way to start.

[Website](https://ng-sama.github.io/) · [LinkedIn](https://www.linkedin.com/in/nikhil-gnanavel) · [Substack](https://nikhilgnanavel.substack.com/) · [Medium](https://medium.com/@nikhil_gnanavel) · [X](https://x.com/_the_real_ng_) · [Luma](https://luma.com/user/usr-jOJp8i8NUydAfFB)
