# Modified Gravity & Dark Energy: Bridging Fundamental Theory and Large-Scale Structure

**Last updated:** 2026-12-10

## 1. The Science

The accelerated expansion of the universe (discovered 1998) can be explained by either:
- A **cosmological constant** Λ (simplest, fine-tuning problem)
- **Dynamical dark energy** — a new field with time-varying equation of state w(a)
- **Modified gravity** — alterations to GR on cosmological scales

DESI 2024 BAO data hints at w₀wₐCDM being preferred over ΛCDM at ~3.9σ (with DESY5 + Planck + ACT), reinvigorating interest in both dynamical DE and modified gravity. DESI DR2 (2026) strengthens this further, with multiple analyses confirming the hint while debate continues about whether a single BAO bin drives the signal.

### Key Frameworks

| Model Class | Examples | Screening | Key Observable |
|---|---|---|---|
| **f(R) gravity** | Hu-Sawicki | Chameleon | Enhanced P(k) at k > 0.1 h/Mpc, modified HMF |
| **Horndeski / scalar-tensor** | Galileon, K-essence, Brans-Dicke | Various | Scale-dependent growth, ISW effect |
| **DGP braneworld** | nDGP | Vainshtein | Modified growth rate f(z) |
| **w₀wₐCDM** | CPL parameterization | N/A | BAO, distances, growth |
| **μ-Σ parameterization** | Phenomenological | N/A | Metric potentials vs matter |

## 2. Bridging Topics

### 2.1 Particle Physics Origins of Dark Energy
- Quintessence fields connect to high-energy physics (axion-like particles, moduli)
- f(R) gravity can be seen as a scalar field theory (scalaron) with specific potential
- Screening mechanisms have analogs in particle physics (symmetron ↔ symmetry breaking)

### 2.2 Modified Gravity ↔ Neutrino Mass Degeneracy
- f(R) gravity and massive neutrinos produce degenerate effects on P(k) at k ~ 0.1-1 h/Mpc (Baldi et al. 2014)
- Breaking this degeneracy requires multi-probe analysis (CMB lensing + galaxy clustering + cluster counts)
- MG-NECOLA (arXiv:2604.19613): Field-level emulator for f(R) + massive neutrino cosmologies

### 2.3 BBN Constraints on Dark Energy
- Early Dark Energy models are constrained by BBN: modified expansion rate at T ~ MeV shifts light element abundances (arXiv:2512.11163)
- Fisher analysis shows D/H and Y_p are most sensitive to EDE at T ~ 0.01-1 MeV
- **NEW (2026-09):** Growing body of work testing teleparallel gravity extensions (f(T,L_m), f(T,B), f(Q,L_m)) using BBN as early-universe anchor + DESI/SNe/CC as late-time probes (arXiv:2509.20309, 2603.11760, 2601.14729, 2604.23793). Creating unified early-to-late constraining pipelines.
- **NEW (2026-09):** f(R,G,T) framework tested via BBN (arXiv:2607.17252) — extends to Gauss-Bonnet invariant.
- **NEW (2026-09):** No-go result for Hubble-cutoff holographic DE in Einstein-Cartan torsion cosmology (arXiv:2607.16370).
- **NEW (2026-09):** Horndeski phantom-divide crossing (arXiv:2605.26259) and sound of dynamical DE (arXiv:2606.00411) constrained with Planck PR4 + DESI DR2.

### 2.4 Dark Energy ↔ Dark Matter
- Some unified models have DE and DM as aspects of a single field
- Interacting DE-DM models modify both expansion history and structure growth

**NEW (2026-12-10): Post-DESI field-health tracking**
- Zhang, "Diagnosing dark energy in the post-DESI era: From effective dynamics to multi-probe consistency tests" (arXiv:2612.04947, Invited Review, *Sci. China-Phys. Mech. Astron.* 69, 120401) — Comprehensive review arguing the field is moving "from parameter fitting toward multi-sector physical diagnosis": DDE, IDE, modified gravity, early-DE, ν-mass, and sound-horizon calibration are framed as a single degenerate diagnostic problem requiring joint multi-probe consistency tests rather than independent fits. Explicitly cites EFTCAMB/hi_class/IDECAMB as the standard Horndeski-EFT/interacting-DE toolchain. **Action item**: cite as the framing reference for this file's introduction; our CubicGalileonEmu-style tools should aim for interoperability with this toolchain's output conventions.
- "DESI Observationally Compatible String-inspired Gravity" (arXiv:2612.09251, submitted 2026-12-05) — Six Einstein-Gauss-Bonnet (string-inspired) inflationary dark-energy models, viable through inflation and late times, tested against Pantheon+/DESI BAO/H(z)/CMB; late-time dynamics collapse to near-constant scalar field/potential, all six beat ΛCDM on χ² and AIC, and mildly relieve the H0 tension at 1σ. One more entry in the growing "beats ΛCDM on post-DESI AIC" list (now includes CPL w0waCDM, the genetic-algorithm scalar-tensor reconstruction of 2611.34512, and this EGB family) — **tracking recommendation**: maintain a running count/table of independent modified-gravity/DE families claiming post-DESI-DR2 AIC preference over ΛCDM as a field-health metric, updated each cycle.

### 2.5 The "Single Scalar / Single Geometry Unifies Everything" Trend (NEW 2026-10-24)
Multiple independent groups are now proposing single mechanisms that simultaneously resolve two or more of the current DESI-era anomalies (phantom-divide crossing, negative/sub-minimum Σmν, H0 tension):

| Model | Mechanism | Anomalies addressed | Ref |
|---|---|---|---|
| ACG (Asymptotic Cubic Galileon) | Horndeski subclass, minimally coupled | Phantom crossing | arXiv:2606.20794 |
| Dark dimension | Swampland → micron-scale extra dim, KK graviton DM | Phantom crossing (via evolving DM mass), ν mass, sterile DM | arXiv:2610.04909 |
| MaVaN pNGB | Exponential coupling of pNGB to ν mass | Phantom crossing AND sub-minimum Σmν simultaneously | arXiv:2610.10195 |
| Coupled thawing quintessence | Cosine / double-exponential hilltop potentials | Phantom crossing (apparent, no real phantom field) | arXiv:2610.23497 |
| f(R) partial DM geometrization | Exact ΛCDM-matched background, fraction ξ of DM is geometric | DM↔geometry degeneracy, growth constraints | arXiv:2610.30201 |

**Implication for MCP server**: a dedicated `compare_unification_models(anomaly_set)` tool that scores each of these frameworks against the same DESI DR2 + CMB + SN dataset would be a high-value, differentiated addition — no single existing tool currently performs this comparison.

**NEW (2026-11-26):** Coupled quintessence with exponential mass coupling (arXiv:2611.14584) joins this unification trend: m_c(φ)∝e^(−βφ/M_Pl) relaxes the DESI neutrino-mass tension to be consistent with oscillation-experiment lower bounds at 2σ (normal ordering) *without* phantom-divide crossing, and does so more effectively than competing interacting-DE models that instead favor unphysical negative Σmν. Add to the unification table above as a sixth row (Mechanism: coupled quintessence / exponential DM-φ coupling; Anomalies addressed: sub-minimum Σmν, without needing phantom crossing).

### 2.6 Flagship Emulator Integration Target: CubicGalileonEmu (NEW 2026-11-26)

**arXiv:2611.18211** "Cubic Galileon Gravity on Nonlinear Scales with Hi-COLA for LSST Year 1" (Zanoletti, Sen Gupta, **Ramachandra**, Baker, Fiorini, Heitmann, Jones, Leonard, Li, Šarčević — LSST DESC) presents a GPR emulator for the 3D nonlinear matter power spectrum boost in Cubic Galileon gravity, trained on Hi-COLA simulations:
- 5-parameter LHS: Ω_m0, n_s, A_s, h, f_φ (the Horndeski background/growth/lensing parameter)
- ≲2% accuracy vs Hi-COLA at fiducial cosmology, ≲5% vs full N-body EFT-RAMSES
- Validated for unbiased LSST Y1 3×2pt (weak lensing + galaxy clustering) parameter inference under conservative baryon scale cuts
- **Public code**: `CubicGalileonEmu` (github.com/LSSTDESC/CubicGalileonEmu, gallery at nesar.github.io/CubicGalileonEmu/), forecast pipeline `CarolaZano/CubicGalileon_Forecasts` (built on CCL + DESC_SRD covariances)

Since Nesar is a co-author and the code is already public with a working gallery, **this should be the flagship first tool wrapped by `modified-gravity-mcp-server`** — much lower integration friction than FREmu/e-MANTIS/MG-NECOLA, and it fills exactly the gap the paper itself identifies: existing nonlinear MG emulators (Hu-Sawicki f(R), nDGP) conventionally fix the background to ΛCDM, while Cubic Galileon modifies background+growth+lensing jointly with a single extra parameter f_φ.

### 2.7 μ(a)/Σ(a) Reconstruction from Combined Data (NEW 2026-11-26)

**arXiv:2611.18558** (Gallavotti & Silvestri) performs a joint non-parametric reconstruction of effective dark energy density Ω_X(a) and gravitational response functions μ(a), Σ(a) from CMB + DESI DR2 BAO + Pantheon+ + DES Y3 6×2pt, with and without a theory-motivated correlation prior from stable Horndeski models. Finds a persistent Ω_X maximum at z≈0.5–0.7 (phantom-divide crossing) already present in CMB+BAO alone and robust to allowing clustering/lensing modifications; μ, Σ show weaker but suggestive enhancements over the same redshift range, while LSS data alone favors reduced lensing response Σ<1. Interpreted via Generalized Brans-Dicke theories. Good template for a `reconstruct_mu_sigma(dataset_combo)` tool — nonparametric reconstruction as an alternative/complement to the parametric `compare_unification_models` concept above.

## 3. Existing Computational Tools

### Linear Boltzmann Solvers (Modified Gravity)

| Code | Base | MG Models | Status |
|---|---|---|---|
| **MGCAMB** | CAMB | μ-Σ, f(R), symmetron, dilaton, DES param. | Active, nonlinear extension via ReACT (2024) |
| **hi_class** | CLASS | Full Horndeski, EFT of DE | Active v3.0, used by DESI 2024 for MG constraints |
| **EFTCAMB / H-EFTCAMB** | CAMB | EFT of DE, Horndeski (Python-wrapped) | Active |
| **mochi_class** | CLASS | Stability-by-construction parametrizations | Active |
| **MGCLASS II** | CLASS | μ-Σ parameterization | Active |
| **ISiTGR** | CAMB | μ-Σ, growth index | Active |

### N-body Codes for Modified Gravity

| Code | Base | MG Models | Notes |
|---|---|---|---|
| **ECOSMOG** | RAMSES | f(R), DGP, symmetron | AMR, most accurate |
| **MG-GADGET** | Gadget | f(R) | Tree-PM |
| **ISIS** | RAMSES | f(R), symmetron, DGP | AMR |
| **PySCo** | Python | f(R), MOND, time-dep G | Fast PM, ~1 CPU-hr for 512³, ideal for emulators |
| **MG-PICOLA** | COLA | f(R), DGP | Approximate, fast |
| **RayMOND** | RAMSES | MOND | AMR |
| **CONCEPT + mochi_CLASS patch** (NEW, arXiv:2611.06330, 2026-11-05) | CONCEPT/CLASS | w₀wₐCDM, Hu-Sawicki f(R), cubic Galileon (+massive ν) | First Horndeski implementation in an N-body code; treats MG as effective DE fluid with linear perturbations evolved via synchronous-gauge metric perturbations. Up to 40% GR deviation for f(R), <25% for cubic Galileon. |
| **Mercury (Hg)** (NEW, arXiv:2611.03637, 2026-11-05) | Particle-mesh, relativistic | Full Horndeski α-basis (α_K, α_B, α_M, α_T) | Interfaces with hi_class for both phenomenological α-function and covariant Horndeski theories (nKGB, Cubic Galileon, Brans-Dicke). Validated against hi_class linear regime; intermediate step toward fully nonlinear Horndeski sims. |

### Emulators

| Emulator | Parameters | Observable | Accuracy |
|---|---|---|---|
| **FREmu** | f(R) + ΛCDM params | Nonlinear P(k) | Trained on Quijote-MG |
| **e-MANTIS** | f(R) + wCDM | Halo mass function | Percent-level |
| **GokuEmu** | 10-param (w₀, wₐ, Σmν, Neff, αs + 5 base) | P(k) to k~10 h/Mpc | 1-5% |
| **COMET v2** | ΛCDM + mν | Galaxy P(k) multipoles (EFT/VDG) | Sub-percent |
| **MG-NECOLA** | f(R) + massive ν | Field-level density | ~1% P(k) to k~1 h/Mpc |
| **cGAN f(R)→ΛCDM** | f(R) | Full density field | arXiv:2407.15934 |
| **EuclidEmulator2** | 8-param (w₀, wₐ, mν) | P(k) | Percent-level |
| **CosmoPower** | Various | CMB + P(k) (neural net) | Fast, differentiable |
| **OLÉ** | Any (online learning) | Any observable | 30-350× speedup, auto-adapts |
| **CubicGalileonEmu** (NEW, arXiv:2611.18211, 2026-11-13) | 5-param (Ω_m0, n_s, A_s, h, f_φ) | Cubic Galileon nonlinear P(k) boost | ≲2% vs Hi-COLA, ≲5% vs EFT-RAMSES; public (LSSTDESC/CubicGalileonEmu), Nesar co-authored — **flagship integration target** |

### Inference Frameworks

| Framework | Description |
|---|---|
| **Cobaya** | Modular Bayesian inference (MCMC, nested sampling) |
| **MontePython** | MCMC for CLASS-based analyses |
| **CosmoSIS** | Modular cosmological parameter estimation |
| **Cosmosis** | Pipeline-based inference |

## 4. MCP Server Opportunities

### Proposed: `modified-gravity-mcp-server`

**Tools to expose:**
1. `compute_mg_power_spectrum(model, params)` — P(k) for f(R), nDGP, Horndeski via hi_class/MGCAMB
2. `compute_growth_rate(model, params, z)` — f(z)σ₈(z) predictions
3. `compare_with_data(model, params, dataset)` — Quick χ² against DESI BAO, DES cosmic shear
4. `screening_scale(model, params, environment)` — Where does screening kick in?
5. `mg_bbn_constraints(model, params)` — Cross-check with BBN bounds (connect to bbn-mcp-server)
6. `emulate_fR_pk(fR0, n, omega_m, ...)` — Fast FREmu predictions

### Cross-server Architecture
```
CMB-MCP (CLASS) ←→ MG-MCP (hi_class) ←→ BBN-MCP (PRyMordial)
         ↕                    ↕
    LSS-MCP (emulators)   Collider-MCP (MadGraph)
```

## 5. Key References

- DESI Collaboration, "DESI 2024 VI: Constraints on Models of Dark Energy", arXiv:2404.03002
- "BBN constraints on f(T,L_m) gravity", EPJC 2026, arXiv:2509.20309
- "The sound of dynamical dark energy and modified gravity", arXiv:2606.00411
- Ladeira et al., "Joint Constraints on Neutrinos and Dynamical DE in Minimally Modified Gravity", arXiv:2601.02077
- Wang et al., "Extending MGCAMB tests of gravity to nonlinear scales", JCAP 11 (2024) 003
- Bellini et al., "hi_class: Horndeski in CLASS", JCAP 02 (2020) 008
- Hu & Sawicki, "Models of f(R) Cosmic Acceleration", PRD 76 (2007) 064004
- Bai & Xia, "FREmu: Power Spectrum Emulator for f(R)", arXiv:2405.05840
- Saadeh et al., "MG-NECOLA", arXiv:2604.19613
- PySCo: Music et al., A&A (2025), arXiv:2410.xxxxx
- Giovanetti et al., "Insights for EDE with BBN", arXiv:2512.11163
- Yang et al., "GokuEmu", arXiv:2501.06296
- Verhoeve et al., "An efficient one-loop EFTofLSS framework for Vainshtein-screened Horndeski gravity", arXiv:2607.26945 (PyBird extended to MG; BOSS+DESI DR2 constraints on Horndeski α_i)
- Ye et al., "ℋ-EFTCAMB: Cobaya-Integrated Extension of EFTCAMB for Covariant Horndeski Gravity", arXiv:2603.01662 (Arbitrary Horndeski Lagrangian support)
- Miranda et al., "Cosmological constraints and standard sirens forecasts for non-dynamical DE in Horndeski gravity", arXiv:2608.04079 (Extended Cuscuton + ET/CE forecasts)
- Gómez-Valent et al., "Safe Phantom Divide Crossing from Unscreened NMC to Gravity", arXiv:2609.10133 (α > 0 NMC regime crosses w = −1 while satisfying BBN + Cassini)
- Campanella Galanti & Piattella, "Partial geometrization of dark matter in metric f(R) gravity: Exact reconstruction and growth constraints", arXiv:2610.30201 (2026-10-24)
- "Effective Neutrino Mass and Apparent Phantom Crossing" (MaVaN pNGB), arXiv:2610.10195 (2026-10-24)
- "Can coupled thawing quintessence reproduce DESI DR2? A test with two potentials", arXiv:2610.23497 (2026-10-24)
- "Are Dynamical Dark-Energy Cosmologies Old Enough?" (stellar-age consistency test), arXiv:2610.27209 (2026-10-24)
- Song, Icaza-Lizaola, Oh, Zheng, "Model-independent parameters from DESI DR1 LRG2 with an explicitly varying power-spectrum shape" (GP emulator for shape-marginalized AP+fσ8), arXiv:2610.21235 (2026-10-24)
- "Horndeski Gravity as an Effective Dark Energy Fluid in Cosmological N-body Simulations" (CONCEPT + mochi_CLASS), arXiv:2611.06330 (2026-11-05)
- "Mercury (Hg): a relativistic N-body simulation for Horndeski gravity", arXiv:2611.03637 (2026-11-05)
- Zanoletti, Sen Gupta, Ramachandra, Baker, Fiorini, Heitmann, Jones, Leonard, Li, Šarčević (LSST DESC), "Cubic Galileon Gravity on Nonlinear Scales with Hi-COLA for LSST Year 1", arXiv:2611.18211 (2026-11-13) — CubicGalileonEmu
- "A Positive Turn: Coupled Quintessence and Cosmological Neutrino Masses", arXiv:2611.14584 (2026-11-10)
- Gallavotti & Silvestri, "Reconstruction of Dynamical Dark Energy and Gravity from latest cosmological data", arXiv:2611.18558 (2026-11-13)
- **NEW (2026-12-03):** Mukherjee & More, "Probing Dynamical Dark Energy with Hyper Suprime-Cam Year 3 Cosmic Shear", arXiv:2611.34650 (2026-11-25) — HSC-Y3 cosmic shear (25M galaxies, 416 deg², 4 tomographic bins) + DESI DR2 BAO + DOVEKIE DES5yr SNe + BBN priors gives a CMB-independent, lensing-anchored w₀wₐCDM fit: w₀=−0.832⁺⁰·⁰⁷¹₋₀.₀₅₉, wₐ=−1.23⁺⁰·⁶⁶₋₀.₄₄ (2.4σ preference for dynamical DE), with S₈=0.772±0.031 robust to the DE extension. Another independent confirmation of the DESI-driven w₀wₐ signal from a different probe combination — add to the growing list of cross-checks (alongside DESI DR1/DR2 BAO, Pantheon+, Union3).
- **NEW (2026-12-03):** Artola, Alestas, Efstratiou & Paraskevas, "A Genetic Algorithm Approach to Reconstructing Scalar-Tensor Lagrangians", arXiv:2611.34512 (2026-11-25) — Genetic-algorithm/symbolic-regression search over scalar-tensor Lagrangians F(φ), U(φ), self-consistently forward-modeling expansion history + growth, fit against DESI DR2 BAO + Pantheon+/SH0ES + CMB distance priors + fσ8, under Solar-System γ and BBN G-variation constraints. Best of 64 runs: Δχ²=−16.6 vs ΛCDM (vs. −10.6 for CPL); preferred F(φ)=c₁φ²+e^φ(1−c₂φ), phantom at z≳0.5, w→−1 at low z. **New automation paradigm for the MG/DE tooling space** — symbolic regression over the full theory space rather than fixed-parameterization fits or our emulator-based (CubicGalileonEmu) approach; code not yet public but worth tracking as a potential MCP tool pattern (`reconstruct_scalar_tensor_lagrangian`).
