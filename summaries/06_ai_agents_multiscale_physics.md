# AI Agents for Multi-Scale Physics: ArgoLOOM, MCP Servers, and the Quarks2Cosmos Pipeline

**Last updated:** 2026-11-26

## 1. The Vision

The fundamental physics landscape spans scales from femtometers (nuclear/particle physics) to gigaparsecs (cosmology). Computational tools at each scale are mature but siloed. **The opportunity**: AI agents can orchestrate cross-scale calculations, routing particle physics inputs through cosmological codes and back, enabling systematic exploration of BSM parameter spaces that would otherwise require expert knowledge of multiple code ecosystems.

## 2. Existing Multi-Scale AI Systems

### 2.1 ArgoLOOM (arXiv:2510.02426)

**Architecture**: Orchestrator + domain-specific toolkits + knowledge base (FAISS/RAG)
- **Cosmology**: CLASS (Boltzmann solver → CMB, P(k), LSS)
- **Collider Physics**: MadGraph5_aMC@NLO (Monte Carlo event generation)
- **Nuclear/QCD**: DIS kinematics mapping, detector smearing, PDFs
- **Knowledge Base**: arXiv papers indexed via sentence-transformers + FAISS

**Strengths**: 
- Cross-frontier calculations in a single dialogue
- Sterile neutrino as demonstrator BSM case study
- Reproducibility via runcards, seeds, citations

**Limitations**:
- Runs on local workstations only
- OpenAI API dependency (GPT backbone)
- No MCP protocol — custom tool-calling scheme
- Limited to CLASS + MG5 (no BBN, no emulators, no N-body)

### 2.2 HEP-KE MCP Server Ecosystem

| Server | Port | Domain | Tools |
|---|---|---|---|
| **spectra-mcp-server** | 8000 | Spectroscopy / stellar | HEP-KE |
| **gaia-mcp-server** | 8001 | Astrometry / Gaia data | HEP-KE |
| **lattice-mcp-server** | 8002 | Lattice QCD | HEP-KE |
| **bbn-mcp-server** | 8003 | Big Bang Nucleosynthesis | nesar |
| **multiagent-client-demo** | — | Multi-agent client | HEP-KE |
| **sterile-nu-bbn-server** | — | Sterile-ν × BBN bridge | nesar-ai-assistant |
| **inelastic-dm-server** | — | Relic abundance ↔ inelastic DD | nesar-ai-assistant |
| **lz-dark-sector-bridge** | — | LZ 248 keV event theory bridge | nesar-ai-assistant |
| **hydroemu-mcp-server** | — | Hydro-cosmology emulator (cosmohydro_emu, 14 stats) | nesar-ai-assistant |

### 2.2.1 NEW (2026-11-26): Observational-Data MCP Server Family

A parallel, fast-growing family of **observational cosmology data servers** launched under nesar-ai-assistant (created 2026-11-04, standardized README/architecture pass 2026-11-25), built on a shared `mcp-server-toolkit` scaffold (ArtifactResult + tool discovery + CLI + publish_outputs, extracted from the spectra-mcp-server pattern):

| Server | Surveys / Data | Tools |
|---|---|---|
| **clusters-mcp-server** | Planck PSZ2, SPT-SZ/SPTpol/ECS/3G, ACT DR6, eROSITA eRASS1, DES Y6 WaZP | 22 (catalog + selection function + WL mass fitting) |
| **weak-lensing-mcp-server** | DES Y6 chains, shear correlation (CAMB halofit + Limber), B-mode null tests | — |
| **cmb-data-mcp-server** | CMB chains/power spectra | — |
| **galaxy-surveys-mcp-server** | BAO ladder (DESI DR2, DES Y6, eBOSS), n(z) (Euclid DR1), fσ8, SFMS | — |
| **sn-mcp-server** | SALT2 standardization, SN Hubble diagram, SN 2011fe light curve | — |

All five use a standardized "data kind" taxonomy (catalog / summary_statistic / published_result / meta / dispatch) and report bundled-vs-download-vs-query access tiers explicitly in their READMEs — a cleaner provenance convention than our theory-side servers currently use. **Integration opportunity**: our BBN/sterile-ν/MG/DM theory servers could consume this family's published chains directly (e.g. `mg_bbn_constraints` cross-checked against `cmb-data-mcp-server`'s DESI DR2+CMB chains) instead of hand-copied literature numbers — closing the loop between our theory tools and real released data products.

**Design pattern** (from spectra-mcp-server):
- Every tool returns `{status, files, message, metadata}` (ArtifactResult)
- Arrays move between tools as **file paths**, never through agent context
- Streamable HTTP transport (`--transport streamable-http`)

### 2.3 Multi-Agent System for Cosmological Parameter Analysis (arXiv:2412.00431)
- Automated MCMC pipeline with AI agents
- Agents decide which datasets to use, configure Cobaya runs, interpret results
- Proof of concept for AI-assisted cosmological inference

### 2.4 The AI Cosmologist (arXiv:2504.03424)
- Agentic system for automated data analysis in cosmology
- Focus on CMB data processing and parameter extraction

### 2.5 ParticlePhysics-MCP-Server
- PDG data access via MCP (github.com/uzerone)
- Particle properties, decay modes, natural-language queries
- Useful building block for cross-scale calculations

## 3. Proposed Q2C MCP Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Q2C ORCHESTRATOR                       │
│  (AI Agent with access to all servers below)            │
│  Input: "What BBN constraints exist on f(R) gravity?"   │
│  → Routes to BBN + MG servers, synthesizes results      │
└───┬──────┬──────┬──────┬──────┬──────┬──────────────────┘
    │      │      │      │      │      │
    ▼      ▼      ▼      ▼      ▼      ▼
┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐
│ BBN  ││Sterile││  MG  ││  DM  ││ CMB  ││Collid│
│:8003 ││ ν    ││:8004 ││:8005 ││:8006 ││er    │
│      ││:8007 ││      ││      ││      ││:8008 │
└──────┘└──────┘└──────┘└──────┘└──────┘└──────┘
  PRyM    CLASS   hi_class  micrO   CLASS   MG5
  ordial  +custom +MGCAMB   MEGAs   /CAMB   /pylhe
```

### Design Principles
1. **Each server is self-contained**: Works standalone, no inter-server dependencies
2. **ArtifactResult convention**: All tools return `{status, files, message, metadata}`
3. **File-based data transfer**: Large arrays as CSV/HDF5, referenced by path
4. **Cross-server queries via orchestrator**: Agent chains tool calls across servers
5. **Human-readable outputs**: Every computation produces a plot + narrative summary
6. **Tests + CI/CD**: pytest, GitHub Actions, reproducibility checks

## 4. Implementation Priority

Based on scientific impact, tool maturity, and publication potential:

| Priority | Topic | MCP Server | Why |
|---|---|---|---|
| **1** | BBN (existing) | bbn-mcp-server | Already built, extend with BSM scenarios |
| **2** | Sterile ν bridge | sterile-nu-mcp-server | Natural extension of BBN, connects to N_eff, CLASS, ArgoLOOM |
| **3** | Modified gravity | mg-mcp-server | DESI interest, hi_class/MGCAMB mature |
| **4** | Neutrino mass | Extend CMB/LSS server | GokuEmu / COMET integration |
| **5** | Dark matter | dm-mcp-server | micrOMEGAs integration, broadest scope |

## 5. Key References

- Bakshi et al., "ArgoLOOM", arXiv:2510.02426
- Laverick et al., "Multi-Agent System for Cosmological Parameter Analysis", arXiv:2412.00431
- Moss, "The AI Cosmologist I", arXiv:2504.03424
- Tam, Grosset, Banesh, Ramachandra et al., "InferA: smart assistant for cosmological ensemble data", SC Workshops '25
- Coburn, Wells, Ramachandra, "A Multi-Agent System for Automated Cosmological Data Analysis", in prep (2025)
- Model Context Protocol specification: https://modelcontextprotocol.io
- **NEW (2026-09-10):** Vu et al., "Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents", arXiv:2609.00006 — source-code analysis of 11 harnesses including **Hermes (Nous Research)**, defines harness engineering as a discipline
- **NEW (2026-09-10):** "Building MCP-native hierarchical AI scientist ecosystems", Frontiers in AI (2026) — surveys dynamic MCP-native pipelines for science
- **NEW (2026-09-10):** AgentBrew (arXiv:2609.05837): offline training framework for MCP tool-use agents, tested on GitHub/Notion/PostgreSQL
- **NEW (2026-09-10):** Security audit of MCP configurations (arXiv:2609.07360): 16% carry defects, 9.8% unpinned MCP server versions
- **NEW (2026-09-10):** MCP tool-calling reliability on edge devices (arXiv:2609.07370): benchmarks sub-2B SLMs for MCP on Raspberry Pi, Jetson Nano
- **NEW (2026-09-10):** Stein, "How are AI agents used? Evidence from 177,000 MCP tools", arXiv:2603.23802 — action tools now 65% of MCP ecosystem (up from 27%)
- **NEW (2026-10-08):** Hardware-safety-gated LLM control of trapped-ion experiments via MCP, arXiv:2606.27231 — First MCP-mediated AI control of physics hardware. ARTIQ MCP server + safety-filter proxy with authorization tokens. Agent builds full calibration stack autonomously. **Qualitative leap: MCP enters experimental physics hardware control.**
- **NEW (2026-10-08):** VASPilot: Multi-agent DFT automation via CrewAI + MCP, arXiv:2508.07035 — 5 MCP servers for complete VASP workflow. Validated on band structures, convergence tests, lattice optimization. Modular MCP design extensible to other codes.
- **NEW (2026-10-08):** LAP (Lab Agent Protocol), arXiv:2606.03755 — Fills agent-to-instrument gap between MCP and A2A. InstrumentCard, safety fences, physically-typed MeasurementResult. Transport-compatible with MCP/A2A.
- **NEW (2026-10-08):** Paper2Agent (Nature, Sep 16, 2026) — Automatic MCP server generation from paper + code repo. Creates "virtual corresponding authors." Demonstrated on AlphaGenome, Scanpy, TISSUE. **Meta-tool for MCP ecosystem growth.**
- **NEW (2026-10-08):** Catalyst-Agent with 5 MCP servers for heterogeneous catalyst screening, arXiv:2603.01311 — GPT-5.2 orchestrator, 23-34% success rate on ORR/NRR/CO₂RR.
- **NEW (2026-10-08):** AgentBuild for Rietveld refinement via GSAS-II + MCP + A2A, arXiv:2606.12834 — Contract-based agent construction with rubric-driven meta-optimization.
- **NEW (2026-10-24):** PhysClosureBench, arXiv:2610.21767 — 50 expert-verified, goal-specified physics research tasks (strong-field, attosecond physics) with a 20-criterion "Atomic Score" and a 5-level "Research Closure" (RC0–RC4) rubric measuring how fully an agent-run investigation resolves its stated research question. **Directly applicable as a self-audit framework** for our own MCP-server-driven cosmology/DM workflows, which currently lack a formal closure metric.
- **NEW (2026-10-24):** Explore/Confirm measurement misallocation, arXiv:2610.25111 — Wellocate benchmark shows LLM agents systematically misallocate exploration vs. confirmation budget under noisy readings. Relevant any time our MCP servers hand off iterative parameter-scan decisions (sterile-ν grid scans, f(R) emulator sampling) to an LLM loop without an explicit acquisition-function layer.
- **NEW (2026-10-24):** AI Agents Can Already Autonomously Perform Experimental HEP, arXiv:2603.20179 (now v3, gaining traction) — Claude-Code-based "Just Furnish Context" (JFC) framework autonomously executes full HEP analysis pipelines (event selection → background estimation → stats → paper drafting) on ALEPH/DELPHI/CMS open data, producing a genuinely novel Lund-plane measurement with no prior human precedent. Strong architectural reference for structuring our own orchestrator's literature-retrieval + multi-agent-review pipeline.
- **NEW (2026-11-05):** FrontierPhysics, arXiv:2611.06910 — 56-task, 42-physicist, 9-domain end-to-end benchmark (lit review → plan → execute → manuscript), scored with deterministic verifiers + expert rubrics. **Across 22 models / 26 configs, best configuration passes only 46/168 rollouts (~27%)**; main failure mode is "insufficiently rigorous reasoning and limited expert intuition," not knowledge/execution gaps. Strongest quantitative confirmation yet of the PhysClosureBench/Wellocate theme — third such end-to-end-closure benchmark tracked in 4 weeks. Consider benchmarking our own `hep-genesis-alpha-test` bug log against its 20-criterion Atomic Score rubric.
- **NEW (2026-11-05):** Towards AI-Agent-Accelerated Research in HEP: MC Case Study, arXiv:2611.03373 (v2) — LLM agent reproduces a published CEPC Bell-observable analysis under human supervision; value found in faster *scientific iteration* (workflow planning, anomaly diagnosis) rather than faster code generation. Proposes correctness/intervention/researcher-time metrics — directly comparable to our harness-bug tracking framing.
- **NEW (2026-11-05):** instrMCP + q-devBench, arXiv:2610.41717 — New MCP server connecting AI agents to real lab instruments (QCoDeS/QMeasure/JupyterLab) for table-top condensed-matter experiments, with an accompanying live-hardware-control benchmark. **Second MCP-for-hardware-control paper in a month** (after ARTIQ trapped-ion MCP, 2026-10-08) — now a recognizable sub-trend of "MCP enters the lab," distinct from our compute/simulation-focused server stack but worth a watch-item.
- **NEW (2026-11-26):** Han, Uzuoka & Ueda, "Connecting AI Agents to Live Discrete Element Simulations via the Model Context Protocol", arXiv:2611.33926 (2026-11-25) — Open-source `itasca-mcp` (PFC/FLAC/3DEC/MPoint/MassFlow) + `yade-mcp` let an agent read/modify/stop a *running* simulation while a human modeler works at the same console, with the agent noticing the human's live actions. Blind benchmark: 20/21 sessions across 7 LLMs converged a triaxial-sand calibration to the same admissible parameter region unsupervised. **New architecture pattern worth comparing against our dispatch-branch convention** (export_dispatch_pack/set_dispatch/auth_status) — their "submit long job, poll/read/modify/stop while it computes" tool set is a more interactive variant of our submit-and-poll dispatch pattern, relevant if any Q2C MCP tool needs to steer a long-running N-body/MCMC job rather than just launch-and-wait.
- **NEW (2026-11-26):** "From FAIR to AWARE: Data Readiness for Agentic AI in the Earth Sciences", arXiv:2611.25209 (2026-11-18) — Proposes AWARE (Actionable, Well-described, Auditable, Recipe-equipped, Epistemically labelled) as an agent-specific extension of FAIR, arguing FAIR-compliant data can still silently mislead an autonomous agent lacking a domain expert's judgement. Useful design checklist for our observational-data MCP family (§2.2.1): "Epistemically labelled" maps onto our ArtifactResult provenance metadata, but "Recipe-equipped" (does data ship with a worked, agent-followable analysis recipe?) is worth auditing — our `skills/` directories partially cover this but not systematically per-dataset.
- **NEW (2026-11-12):** DarkMatterFM-Registry, arXiv:2611.08583 (Zelko, Bovy, Koblischke; NeurIPS ML4PS 2026) — LLM pipeline extracts 6,145 structured, schema-validated dark-matter model cards from arXiv full texts (97.8% schema-pass, 81% LLM-judged-correct, 0% hallucinated in audit sample), enriches ~2,000 top-priority cards with observables/constraints/theory-to-observable routes, and derives a 25-project community infrastructure roadmap. **Their headline finding — the bottleneck for most high-priority DM models is missing shared infrastructure (general relic-abundance solvers, non-cold Boltzmann-code framework, reusable indirect-detection likelihoods, non-cold-DM Lyman-α likelihood), not missing theory — is close to a direct validation of our MCP-server strategy** of wrapping existing solvers as reusable, composable tools. Registry is public (https://ioanazelko.github.io/darkmatterfm-registry/) and worth mining as a structured source for `lz-dark-sector-bridge`/`inelastic-dm-server` model metadata, or citing as independent evidence for our architectural approach.
