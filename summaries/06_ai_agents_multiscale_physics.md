# AI Agents for Multi-Scale Physics: ArgoLOOM, MCP Servers, and the Quarks2Cosmos Pipeline

**Last updated:** 2026-12-17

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

### 2.2 HEP-KE MCP Server Ecosystem — REORGANIZED (2026-11-30 → 2026-12-01)

**MAJOR INFRASTRUCTURE EVENT:** The entire server fleet below was renamed and (mostly) relocated into the `HEP-KE` GitHub org this cycle, under a new shared standard, machine-readable catalog, and public install site: **https://hep-ke.github.io/hep-servers/** ("HEP-KE Agent Ecosystem"), generated from `HEP-KE/hep-servers`'s `catalog.json`. Current canonical table (supersedes the pre-reorg table this file carried through 2026-11-26):

| Server (current canonical name) | Repo | Tags | HPC |
|---|---|---|---|
| DESC Cosmology MCP Server | HEP-KE/desc_mcp_server | analysis, cosmology | yes |
| Cosmic Emulator MCP Server *(was hydroemu-mcp-server)* | HEP-KE/cosmo-emulator-server | analysis, cosmology | yes |
| Spectra / Power-Spectrum MCP Server *(was spectra-mcp-server)* | HEP-KE/power-spectrum-server | analysis, cosmology | yes |
| Gaia MCP Server *(was gaia-mcp-server)* | HEP-KE/gaia-data-server | data, cosmology | yes |
| Lattice MCP Server *(was lattice-mcp-server)* | nesar/lattice-qcd-server | analysis, nuclear-physics | no |
| BBN MCP Server *(was bbn-mcp-server)* | nesar/bbn-server | analysis, trial, cosmology, nuclear-physics | yes |
| sterile-nu-bbn-server | nesar/sterile-nu-bbn-server | analysis, trial, particle-physics, cosmology | yes |
| inelastic-dm-server | nesar/inelastic-dm-server | analysis, trial, particle-physics | yes |
| Supernova Cosmology MCP Server *(was sn-mcp-server)* | HEP-KE/supernova-data-server | data, cosmology | yes |
| Galaxy Surveys (BAO/RSD+SDSS) *(was galaxy-surveys-mcp-server)* | HEP-KE/galaxy-survey-data-server | data, cosmology | yes |
| CMB Data MCP Server *(was cmb-data-mcp-server)* | HEP-KE/cmb-data-server | data, cosmology | yes |
| Weak Lensing Surveys MCP Server *(was weak-lensing-mcp-server)* | HEP-KE/weak-lensing-data-server | data, cosmology | yes |
| Galaxy Cluster Catalogs *(was clusters-mcp-server)* | HEP-KE/galaxy-cluster-data-server | data, cosmology | yes |
| Science MCP Server (tutorial starter) | HEP-KE/science-starter-server | tutorial | no |
| Server toolkit *(was mcp-server-toolkit)* | HEP-KE/server-toolkit | tutorial (shared lib) | no |
| SLD data (hosted endpoint only; maintained externally by scorrodi) | code: HEP-KE/sld-mcp, hosted: sld-nersc.scorrodi.dev/mcp | data, particle-physics | hosted only |
| OpenCosmo Portal (hosted endpoint only; maintained by michaelbuehlmann) | cosmoexplorer.alcf.anl.gov/mcp | data, cosmology | hosted only |
| **lz-dark-sector-bridge** | nesar-ai-assistant (not yet migrated into catalog) | — | — |

Notes:
- **`sterile-nu-bbn-server` and `inelastic-dm-server` were standardized to the shared HEP-KE layout (v1) but deliberately kept under personal `nesar/`**, not moved into the HEP-KE org — these remain the Q2C-specific theory-bridge servers this repo was built to track.
- Every server now shares an identical directory layout, `[tool.mcp-server]` config, HPC dispatch tool set (`export_dispatch_pack`/`set_dispatch`/`auth_status`), CI (lint + shared contract test + science tests + live stdio smoke test), and a weekly public-data-download check.
- `inelastic-dm-server`'s README confirms two packaged Skills are live: `idm-tour` (guided tour of every tool for the 1.1 TeV/350 keV higgsino benchmark) and `lz-event-inelastic-higgsino` (tests the inelastic-WIMP interpretation of the LZ 248 keV event end-to-end: relic mass, δ window, plane scan, signatures, caveats) — the LZ-event workflow is now a reusable, agent-followable recipe rather than ad hoc tool calls.
- `HEP-KE/hep-servers` ships `_standard/audit.py --write-catalog` and `_standard/sync.py --check --all` as the maintenance commands going forward — **the catalog.json should be the first stop for next week's internal cross-reference section**, rather than polling individual repos' commit histories.

### 2.2.1 Observational-Data MCP Server Family (launched 2026-11-04, migrated into HEP-KE 2026-11-30/12-01)

The five-server **observational cosmology data family** first tracked 2026-11-26 (clusters/weak-lensing/cmb-data/galaxy-surveys/sn, all originally under nesar-ai-assistant) has now been absorbed into the HEP-KE reorg above (see table): `clusters-mcp-server`→`galaxy-cluster-data-server`, `weak-lensing-mcp-server`→`weak-lensing-data-server`, `cmb-data-mcp-server`→`cmb-data-server`, `galaxy-surveys-mcp-server`→`galaxy-survey-data-server`, `sn-mcp-server`→`supernova-data-server`. Their shared scaffold (`mcp-server-toolkit`) similarly became `HEP-KE/server-toolkit`.

Design pattern retained through the migration (originally from spectra-mcp-server):
- Every tool returns `{status, files, message, metadata}` (ArtifactResult)
- Arrays move between tools as **file paths**, never through agent context
- Streamable HTTP transport (`--transport streamable-http`)
- "Data kind" taxonomy (catalog / summary_statistic / published_result / meta / dispatch), bundled-vs-download-vs-query access tiers reported explicitly in READMEs

**Integration opportunity (unchanged)**: our BBN/sterile-ν/MG/DM theory servers (still nesar/) could consume this family's published chains directly (e.g. `mg_bbn_constraints` cross-checked against `HEP-KE/cmb-data-server`'s DESI DR2+CMB chains) instead of hand-copied literature numbers.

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
- **NEW (2026-12-03):** Chai, Kim, Chatterjee, Rose, Kong et al. (ORNL), "QuakeMind: An MCP-Based Tool Ecosystem for Agent-Orchestrated Seismological Workflows", arXiv:2612.03154 (2026-12-02) — Another domain (seismology) independently converging on our exact architecture: MCP server wrapping an established tool chain (SeisBench, PyOcto, GaMMA, NonLinLoc, SourceSpec, SKHASH, GMProcess, ObsPy, GMT) plus workflow-specific Skills and standardized run directories with full parameter/execution/validation provenance. 24-hour real-data demo: 1.68 GB waveform data from 45 stations, 9,600+ phase picks, 26 candidate events, 15 relocated with diagnostic figures and an HTML report; a follow-up prompt hot-swapped PhaseNet for EQTransformer. **Fifth or sixth domain-specific "MCP + Skills + provenance" paper tracked since September** — strong independent confirmation that the HEP-KE server-family pattern (shared standard, catalog, Skills, provenance) is field-general best practice rather than a cosmology-specific idiosyncrasy.
- **NEW (2026-12-03):** Ballerio, Candido, Carrazza & Stegeman, "qibocal-mcp: connecting LLM agents to an open-source calibration framework for superconducting qubits", arXiv:2612.01515 (2026-12-01) — MCP server for live quantum-hardware calibration (Qibocal) with a session model that keeps trial runs separate from platform updates: an agent can only commit an "accepted state" to a git branch for human review after inspecting the evidence, though the server enforces neither the inspection nor the review step. Three five-qubit-chip case studies, including the agent autonomously tracing a defect to a neighboring qubit's leaking drive LO. **Directly validates our dispatch-branch convention** (export_dispatch_pack/set_dispatch/auth_status) as a recognized safe-agent-update pattern — propose on a branch, human reviews the diff, then merge — now independently reproduced in a completely different experimental-physics domain.
- **NEW (2026-12-03):** Unwin, "ADROIT: Agentic Dark matter Reinterpretation and Operator Inference Toolkit", arXiv:2611.38197 (2026-11-27) — See full entry in `04_dark_matter_cross_scale.md`; flagged here too as a second data point (after instrMCP, ARTIQ, qibocal-mcp) of the "agent orchestrates deterministic domain solver, human reviews physics" pattern, this time specifically in dark-matter model-building.
- **NEW (2026-12-03):** Kyrychenko & Roozenbeek, "ACORN: AI CO-Scientist Reporting Norms", arXiv:2611.39484 (2026-11-29) — Publisher-compliant reporting checklist for AI-agent-assisted research (which agent did what, who decided, how to reproduce), drafted by the agent and approved by the human; released as a living community checklist and as an "agent skill" (https://acorn-checklist.github.io/). Directly applicable template for documenting provenance on any Q2C MCP-server output (BBN scans, sterile-ν exclusion plots, CubicGalileonEmu predictions) that ends up feeding a manuscript or collaboration product.
- **NEW (2026-12-03):** Xu, Shen, Ou, Xie, Wu et al., "DeltaScience: Benchmarking AI Agents on Real Scientific Problems", arXiv:2611.35868 (v2, 2026-11-26) — New real-science benchmark: 65 private tasks across 7 discipline groups (incl. physics), 11 model+harness configurations, 3,575 total runs. Best configuration (GPT-6.2 Astra + Codex) scores 61.3/100 but pass^5 reliability drops to 49.2% even at the top; task difficulty explains 52.3% of score variance, while **swapping the harness on a fixed model moved the score more than swapping the model** (+11.0 points). Sixth benchmark in this file's running "capability ceiling exists, reliability lags further, harness matters as much as model" thread (PhysClosureBench → Wellocate → FrontierPhysics → DeltaScience).
- **NEW (2026-12-10):** "AI4Sci-Bench: End-To-End Science Tasks for AI Agents", arXiv:2612.13502 (2026-12-08) — 100 end-to-end tasks co-designed with scientists/PIs at 10+ universities/institutes/national labs, spanning life sciences, chemistry/materials, clinical/population health, physics, math, and neuroscience; agent receives the group's own raw inputs (instrument files, public data, or a simulator) + domain software + time limit, chooses its own method, and a verifier reruns the agent's code against sealed references. Best of 7 frontier models passes only 24.3% single-attempt; 31/100 tasks solved by none. **Two striking positive outliers**: one agent found a lower-energy magnetic ground state for uranium nitride than the contributing lab's own reference (the authors verified it and replaced their reference), and another reproduced 4/6 target patterns in an unsolved human heart-cell model during an unattended 8-hour run. Seventh entry in this file's benchmark-tracking thread, and arguably the strongest methodologically — scientist-sourced tasks + sealed-reference verification is closer to our own "deterministic solver verifies agent output" philosophy than prior general-purpose agent benchmarks. Worth a dedicated row in the benchmark comparison table.
- **NEW (2026-12-10):** "Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities", arXiv:2612.12438 (2026-12-08) — LLM-agent framework (Osprey) drives online optimizers at three DOE facilities (LCLS, FACET-II, ALS) with an operator approving each plan before execution, closing the "orchestration gap" between available optimizer tools and the manual judgment calls (task choice, variables, constraints, hyperparameters) around each run. Results comparable to or better than operator-level performance on FEL intensity tuning, injector start-up sequencing, and RF-phase refinement. **Directly relevant prior art for HPC-dispatch-style human-approval workflows** — a DOE-facility-validated "agent plans, operator approves, agent executes" loop is a strong citable precedent for extending our `export_dispatch_pack`/`set_dispatch`/`auth_status` convention beyond today's manual ALCF/NERSC debug-queue dispatch toward more autonomous job orchestration.
- **NEW (2026-12-17):** Menzo, "Phenomaton: an engine for autonomous particle phenomenology", arXiv:2612.24004 (FERMILAB-PUB-26-0919-T, 2026-12-15) — **The most architecturally mature MCP-for-HEP-phenomenology system tracked to date.** Combines reusable HEP tools (HEPTAPOD) exposed via MCP with "Hylo," a higher-order harness embedding underlying coding-agent harnesses and exposing agent creation/communication/capability-assignment as callable operations — letting a root agent either do calculations directly or spawn worker agents with assigned tool/skill loadouts. ToolBase serves tools+skills; ToolTrace logs every agent interaction, call, and artifact for full audit. Evaluated on exotic Higgs decay phenomenology, with agents constructing, checking, and revising calculation chains during execution. Code public: github.com/tonymenzo/phenomaton. **Closest published analog yet to our own HEP-KE MCP server ecosystem + dispatch-branch design** — multi-agent delegation with a full audit trail is a level beyond the single-agent "propose/review/merge" pattern we've been tracking (qibocal-mcp, ADROIT) and worth a direct architectural comparison next cycle.
- **NEW (2026-12-17):** "The OpenPhysics Research Environment", arXiv:2612.18991 (CERN-TH-2026-346, 2026-12-11) — A second CERN-theory-authored MCP-native agent framework published the *same week* as Phenomaton, but for formal/theoretical physics rather than phenomenology: user and LLM agents share a "research record" organized as a dependency graph that grows only after adversarial review, built on MCP tools + a VS Code extension + a background coordination engine. Demonstrated on a soft-scalar-theorem/asymptotic-symmetry project (new result: relates the Adler zero to a Carrollian charge). Two independent CERN-TH groups converging on MCP-based, audit/review-gated agent research tooling in the same week is a notable field-trend signal — the "adversarial review gates the shared record" pattern is a stricter cousin of our dispatch-branch "propose on a branch, human reviews, then merge" convention and worth comparing explicitly.
- **NEW (2026-12-17):** "SOFIA: An AI agent for dynamical particle simulations, from scientific objective to validated complex materials", arXiv:2612.16800 (soft-matter, 2026-12-10) — Different physics domain (colloidal/soft-matter Brownian/dissipative-particle dynamics via HOOMD-blue) but the same "agent decides, MCP server validates and dispatches to HPC" architecture as our own tools: the MCP server supplies validated simulation templates, pre-flight parameter checks, fixed deterministic analysis routines, and SLURM-cluster dispatch, while the agent cannot modify server-side analysis or bypass the execution tools. In a blind test, SOFIA detected all 10 faulted trajectories (exact cause identified in 6) and never accepted a wrong result on 7 invalid requests; the dominant error source was protocol choices (stopping criteria, run length) rather than agent-written code. **Third independent domain (after qibocal-mcp/quantum and QuakeMind/seismology) confirming "agent plans + MCP-served deterministic validation + HPC dispatch" as a field-general pattern**, not cosmology/HEP-specific — reinforces the architectural case for our own server stack.
- **NEW (2026-12-17):** "IRIS: A Dark Matter Model from LZ Data via Agentic Amplitude Search", arXiv:2612.16001 (2026-12-10) — See full physics entry in `04_dark_matter_cross_scale.md`; flagged here as a fourth data point (after ADROIT, qibocal-mcp, Phenomaton) of "agent proposes a physics model/amplitude, deterministic code fits it against real data" — in this case producing a genuinely new, publishable dark-matter model (156 GeV Dirac DM, 170 keV splitting, interfering scalar exchanges) rather than just reproducing a known result. One of the stronger "agent produces novel physics content, not just automation" examples tracked in this file to date.
