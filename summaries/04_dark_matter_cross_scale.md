# Dark Matter Cross-Scale: From Particle Interactions to Cosmic Structure

**Last updated:** 2026-12-17

## 1. The Science

Dark matter makes up ~85% of the matter in the universe. Its properties bridge particle physics (mass, interaction cross-sections, production mechanisms) and cosmology (relic abundance, structure formation, halo profiles). The key insight: **the same microphysics that determines DM production in the early universe also determines its signal in detectors and its impact on cosmic structure.**

### The WIMP Paradigm and Beyond

| DM Candidate | Mass Range | Production | Detection | Cosmo Signature |
|---|---|---|---|---|
| **WIMP** | 1 GeV – 100 TeV | Thermal freeze-out | Direct detection (nuclear recoil), LHC | CDM-like, standard halo |
| **Sterile ν (WDM)** | keV | Dodelson-Widrow, Shi-Fuller | X-ray line | Small-scale suppression |
| **Axion** | μeV – meV | Misalignment, strings | Axion haloscopes (ADMX) | CDM-like, minihalos |
| **SIDM** | Various | Various | Indirect, direct | Cored halos, diverse rotation curves |
| **Fuzzy DM** | ~10⁻²² eV | Misalignment | Lyman-α | Solitonic cores, interference |

## 2. Bridging Topics

### 2.1 Relic Abundance ↔ Direct Detection
The thermal relic cross section ⟨σv⟩ ~ 3×10⁻²⁶ cm³/s directly connects to:
- Direct detection cross section σ_SI (spin-independent) or σ_SD (spin-dependent)
- Indirect detection (annihilation in halos → γ-rays, positrons)
- Collider production cross section

**NEW (2026-09): LUX-ZEPLIN 248 keV Event**
Multiple groups have responded to a high-energy nuclear recoil event in LZ:
- Higgsino DM interpretation (arXiv:2609.01583, 2609.01590, 2609.01504) — TeV-scale MSSM neutralino
- Inelastic DM interpretation (arXiv:2609.01475) — scalar portal with mass splitting
- Fermionic DM absorption (arXiv:2609.01592)
- **NEW (2026-09-10):** Transition magnetic-dipole DM (arXiv:2609.10453) — endothermic recoil + delayed photon
- **NEW (2026-09-10):** Exothermic DM (arXiv:2609.05204) — complementary to endothermic scenarios
- **NEW (2026-09-10):** Seasonal modulation prediction (arXiv:2609.04181) — ~5 events in full LZ exposure, 3σ for δ > 374 keV. Testable by XLZD and PandaX.
- **NEW (2026-09-10):** LZ→Colliders connection (arXiv:2609.08712) — Higgsino mass splitting from DD mapped to collider signatures
- **NEW (2026-09-10):** Solar capture constraints (arXiv:2609.02775) — complements DD for Higgsino DM
This is a prime example of cross-scale physics: the same particle model determines relic abundance, collider signatures, and direct detection signals. The event count is now 8+ interpretation papers in 10 days.

**NEW (2026-10-08): LZ Theory Response Explosion**
The theory response to LZ230616 has now exceeded 50 papers in ~5 weeks. Key new developments:
- **Inelastic DM via higher-dimensional operator** (arXiv:2610.00645, Oct 1): Dimension-6 operator simultaneously determines relic abundance from freeze-out and inelastic DD signal. Self-consistent model with m_χ ~ few hundred GeV, Δm ~ 300 keV. Exemplary relic-density ↔ DD bridge.
- **Dark photon DM** (arXiv:2609.02868): Unified explanation of both LZ event and Fermi-LAT Galactic γ-ray excess via Sommerfeld-enhanced annihilation + inelastic scattering.
- **Asymmetric inelastic DM** (arXiv:2609.18564): Avoids tension between DD signal and annihilation constraints by depleting symmetric component.
- **Solar capture constraints** (arXiv:2609.21823): Rules out large ranges of elastic DM masses that would explain the LZ event.
- **Vector-like lepton interpretation** (arXiv:2609.08993): BSM lepton sector explaining high-recoil event.

**Dark Dimension DM** (arXiv:2610.04909, Oct 4): Swampland-derived KK graviton dark matter from a single micron-scale extra dimension. Relic abundance fixed by T_i ~ 1 GeV. Evolving dark dimension fits DESI DR2 without phantom crossing — apparent w evolution arises from evolving DM mass.

**NEW (2026-10-24): LZ Theory Response — Multi-Messenger Expansion**
Three more mechanisms added to the LZ 248 keV interpretation cluster this cycle:
- **Coscattering / conversion-driven freeze-out** (arXiv:2610.08648): Singlet-doublet fermion DM with ~100 keV mass splitting + light (250 MeV) dark photon. Conversion into the doublet sector sets the relic abundance (coscattering) while the same interaction is probed by the high-energy LZ recoil. Combining relic + recoil requirements selects m_χ ~ 750 GeV – 1.6 TeV. Clean numerically-specified benchmark for the relic-abundance↔DD calculator.
- **Gauged U(1)_X hidden sector with correlated GW signal** (arXiv:2610.18234): Singlet-scalar VEV simultaneously sets gauge-boson mass, pseudo-Dirac splitting for the inelastic LZ interpretation, AND the frequency/amplitude of a first-order-phase-transition gravitational-wave signal (detectable at μARES/THEIA). Third independent mechanism (after 2610.00645, 2610.08648) linking relic-abundance↔DD to a GW multi-messenger probe.
- **Halo-velocity-tail sensitivity for heavy-element complementarity** (arXiv:2610.21041): Shows the predicted signal in complementary heavy-element direct-detection experiments is highly sensitive to the assumed high-velocity tail of the DM distribution (LMC-perturbation-motivated halo models). **Actionable**: our lz-dark-sector-bridge MCP server should expose a configurable halo velocity-distribution parameter — currently missing.
- **Freeze-in via low reheating** (arXiv:2610.29543): Non-adiabatic low-reheating era boosts the coupling needed for correct freeze-in relic density, pushing some freeze-in benchmarks into direct-detection reach — extends our relic-density↔DD tooling beyond the WIMP paradigm.

**NEW (2026-09): Sub-GeV Thermal-Relic Targets**
- New targets identified via gauged U(1) extensions: L_i-L_j, B-L, B-3L_i (arXiv:2603.03444, Fermilab). Unsuppressed scattering cross sections for complex scalar and Dirac fermion DM accessible at current and future direct detection experiments.
- Scalar portal light DM with non-standard pre-BBN cosmology (arXiv:2609.02501): correlates direct detection with GW signatures (LISA/DECIGO).

**Quantitative pipeline:** Given a BSM model (e.g., MSSM, singlet-doublet, etc.):
1. Compute relic density Ωh² using **micrOMEGAs** or **MadDM**
2. Predict σ_SI, σ_SD for direct detection comparison
3. Predict ⟨σv⟩ for indirect detection
4. Compute collider signatures with **MadGraph5**

### 2.2 Small-Scale Structure Problems
- **Core-cusp problem**: CDM predicts cuspy halos, observations show cores
- **Missing satellites**: Fewer observed dwarfs than predicted
- **Too-big-to-fail**: Predicted massive subhalos not observed
- **Resolution**: Could be baryonic feedback OR new DM physics (SIDM, WDM, fuzzy DM)

### 2.3 DM Direct Detection × Nuclear Physics
- Nuclear form factors F(q) are critical for translating particle-level σ to experimental rates
- Helm form factor (standard) vs. more sophisticated nuclear structure calculations
- Spin-dependent interactions require nuclear shell model calculations
- Connection to nuclear physics codes used in neutrino physics

### 2.4 DM Annihilation × Cosmology
- DM annihilation during recombination modifies CMB (ionization history)
- Planck constrains ⟨σv⟩/m_DM via CMB anisotropies
- Cross-check with relic abundance → powerful consistency test

## 3. Existing Computational Tools

### Particle Physics / BSM

| Code | Purpose |
|---|---|
| **micrOMEGAs** | Relic density, direct/indirect detection rates for arbitrary BSM models |
| **MadDM** | DM phenomenology within MadGraph5 framework |
| **DarkSUSY** | SUSY DM calculations (relic density, detection) |
| **GAMBIT** | Global BSM fitting framework |
| **CheckMATE** | LHC recast tool for BSM searches |
| **SModelS** | Simplified model spectrum database for LHC |
| **DDCalc** | Direct detection rate calculator |
| **nulike** | Neutrino telescope likelihood for DM |
| **PPPC4DMID** | DM annihilation spectra (γ, e⁺, p̄, ν) |

### Cosmological

| Code | Purpose |
|---|---|
| **CLASS** / **CAMB** | CDM/WDM/mixed DM power spectra |
| **ExoCLASS** | CLASS extension for exotic energy injection (DM annihilation/decay) |
| **ETHOS** | Effective Theory of Structure Formation (maps particle physics → LSS) |
| **N-body codes** | Structure formation simulations (Gadget, AREPO, etc.) |
| **Colossus** | Halo model calculations in Python |
| **HMFcalc** | Halo mass function calculator |
| **halomod** | Halo model framework in Python |

### Nuclear Physics

| Code | Purpose |
|---|---|
| **TALYS** | Nuclear reaction code (also relevant for neutron capture, etc.) |
| **NuShellX** | Nuclear shell model for form factors |

## 4. MCP Server Opportunities

### Proposed: `dark-matter-mcp-server`

**Tools to expose:**
1. `compute_relic_density(model, params)` — Ωh² via micrOMEGAs-like calculation
2. `predict_direct_detection(m_dm, sigma_si, target_element)` — Expected recoil spectrum + rate
3. `predict_indirect_signal(m_dm, sigma_v, channel, target)` — γ-ray/ν flux predictions
4. `compute_halo_profile(model, mass, concentration)` — NFW, Einasto, cored profiles
5. `lss_constraints(m_dm, model_type)` — Lyman-α, satellite counts, P(k) suppression
6. `exclusion_plot(experiment, model)` — Current exclusion limits (LZ, XENONnT, DESI)

## 5. Key References

- Jungman et al., "Supersymmetric dark matter", Phys. Rept. 267 (1996) 195
- Feng, "Dark Matter Candidates from Particle Physics", ARAA 48 (2010) 495
- Hochberg et al., "New Thermal-Relic Targets for sub-GeV DM Direct Detection", arXiv:2603.03444
- Freese & Theodosopoulos, "Higgsino DM Interpretation of the LZ 248 keV Event", arXiv:2609.01583
- Cirelli et al., "Tools for model-independent bounds in direct DM searches", JCAP 10 (2013) 019
- Bélanger et al., "micrOMEGAs5.0", CPC 231 (2018) 173
- Amruth et al., "ETHOS", ApJ (2018)
- Tulin & Yu, "Dark Matter Self-interactions", Phys. Rept. 730 (2018) 1
- "Testing Dark Matter Coscattering with the High-Energy LZ Recoil", arXiv:2610.08648 (2026-10-24)
- "Signature of GW from the Hidden Sector in light of the Recent LZ Event", arXiv:2610.18234 (2026-10-24)
- "Testing the inelastic dark matter interpretation of the LZ event with heavy-element experiments" (halo velocity-tail sensitivity), arXiv:2610.21041 (2026-10-24)
- "Detectable Dark Matter Freeze-in via Low Reheating", arXiv:2610.29543 (2026-10-24)
- **NEW (2026-11-26):** Arcadi, Benaco, Di Mauro, Nurmi, Tuominen, "Higgs-portal dark matter beyond kinetic equilibrium", arXiv:2611.28230 (2026-11-20) — Solves the full momentum-dependent Boltzmann equation (rather than the standard momentum-averaged treatment) for scalar/vector/fermion Higgs-portal DM near resonance; finds the standard approximation underestimates relic abundance by up to 10× (pseudoscalar fermionic case) or 2× (scalar/vector), and that the full treatment *strengthens* direct-detection constraints. **Action item**: audit whether `inelastic-dm-server`'s `compute_relic_density` uses momentum-averaged or full Boltzmann solving near resonance — if averaged, document the known bias.
- **NEW (2026-11-26):** Yu & Feng, "Probing Dark Matter via the Migdal Effect in LUX-ZEPLIN Data", arXiv:2611.09106 (2026-11-06) — New LZ 4.2 tonne-year Migdal-effect projected sensitivity for sub-GeV DM (350 MeV–10 GeV): σ_SI limits 6.5×10⁻³⁷–9.6×10⁻⁴² cm², with coupling constraint α≈10⁻¹² for light-mediator models — stronger than or comparable to kaon-decay/stellar-cooling/SN1987A bounds. New LZ-derived exclusion curve to cross-check in `lz-dark-sector-bridge`.

**NEW (2026-12-10): LZ 248 keV thread reactivates after 3-week pause, two structurally new developments**
After a quiet stretch (2026-11-05 through 2026-11-26 logged no new interpretation papers), three new entries appeared:
- **Boosted DM with a 21-cm / structure-formation signature** (arXiv:2612.04498, Rouzbehi et al.): Two-component boosted DM (χ₂χ̄₂→χ₁χ̄₁ conversion, scalar-pseudoscalar portal) fit to the 248 keV recoil (requires m₂ ≳ 123 MeV). **First LZ-248-keV paper to produce a cosmic-structure observable**: the same LZ-motivated parameter region suppresses the small-scale linear matter power spectrum and delays first-galaxy formation, shifting cosmic-dawn 21-cm power-spectrum features to lower z — testable by SKA1-Low. This is a genuinely new cross-scale axis (DD ↔ 21-cm/structure formation, not just DD ↔ relic/collider) that `lz-dark-sector-bridge` does not currently expose.
- **Comprehensive mediator/scattering-type grid with Feldman-Cousins significances** (arXiv:2612.13677, Chattaraj, Majumdar, Papoulias, Srivastava): Systematic scan of spin-1/2 DM × {elastic, endothermic inelastic, exothermic inelastic} × {scalar, vector, pseudoscalar, axial-vector} mediators against public LZ data. Elastic scalar/vector disfavored at any DM mass; elastic pseudoscalar/axial-vector reach 2.6–2.9σ local significance; inelastic scattering (any of the 4 mediators) reaches up to 3.6σ, with |δ| ≳ 80–100 keV required for scalar/vector mediators (spin-dependent mediators favor the event across the full kinematically accessible δ range). **This is now the best available reference benchmark table** for validating `lz-dark-sector-bridge`'s exclusion/significance outputs — it spans essentially the server's full mediator × scattering-type parameter space in one systematic likelihood analysis.
- **Photon-mediated axino-bino scattering** (arXiv:2611.26274): Endothermic transition via photon-mediated EM-current coupling between axino DM and a heavier bino-like neutralino. Halo-DM best fit m≈506 GeV, δ≈326 keV (g_γ=10⁻³ GeV⁻¹); boosted-DM variant allows masses down to a few GeV. Another distinct mediator class (EM transition moment, vs. the scalar/vector/dark-photon/magnetic-dipole/coscattering mechanisms already tracked) — the model-space is now large enough (10+ distinct mechanisms since September) that **a mediator-type × kinematics comparison table is overdue** (flagged previously in the 2026-11-01 entry below, still not built).

**Action items from this reactivation:** (1) add a 21-cm/structure-formation output channel to `lz-dark-sector-bridge` motivated by 2612.04498; (2) use 2612.13677's Feldman-Cousins significance grid as a regression-test reference for the server's own significance calculations; (3) finally build the long-deferred mediator comparison table (mediator type, splitting mechanism, distinguishing prediction, best-fit significance) spanning all ~10+ tracked LZ-248-keV models.
- **NEW (2026-12-03):** Unwin, "ADROIT: Agentic Dark matter Reinterpretation and Operator Inference Toolkit", arXiv:2611.38197 (2026-11-27) — **Closest published analog to our own server design philosophy.** LLM-agent-orchestrated toolkit wrapping established deterministic DM analysis codes: (i) fits EFT operators to direct-detection signals, (ii) constructs particle models from natural-language descriptions, (iii) fits specified particle models to signals, (iv) tests models against relic-density/collider/direct/indirect-detection constraints simultaneously. Explicitly frames the division of labor as "agents assist preparation, deterministic codes evaluate physical consequences, human reviews physics assumptions" — same philosophy as `inelastic-dm-server`/`lz-dark-sector-bridge`, but generalized to *construct* new particle models rather than evaluate one fixed model. **Action item**: read in full for a natural-language "build a DM model" front-end pattern that could sit upstream of our fixed-model servers.
- **NEW (2026-12-03):** Ahriche, Baouche, Deandrea, Khojali & Nasri, "Neutrino Masses, Dark Matter, and Collider Constraints in a [SU(2)×U(1)]² Model", arXiv:2611.41882 (2026-11-30) — Scotogenic-type SM extension (SU(2)_L×SU(2)_H×U(1)×U(1)) in which an exact Z₂ forbids tree-level neutrino Dirac masses (generated at one loop) and stabilizes the DM candidate, which can be a Majorana fermion, inert scalar, or hidden vector boson depending on mass hierarchy. Constrained with LZ direct-detection bounds + LHC Z′/Z″ dilepton searches + EW precision/Higgs data. One more ν-mass↔DM unification template for the cross-scale model-inventory table.

**NEW (2026-12-17): ⚠️ LZ230616's own efficiency curve and central energy are now disputed — every existing fit in the model zoo needs re-checking**

- **Newstead & Dent, "An inconsistency in the efficiency curve of the LZ230616 nuclear-recoil event and a reinterpretation with an S1-S2 likelihood analysis", arXiv:2612.25030 (2026-12-16)** — The single most consequential LZ-248-keV paper since the original event report. Simulating LZ's detector in its own EFT2024 configuration with NEST, the authors find the *published* NR efficiency curve falls off 2.6× too fast at the upper edge of the search region (the roll-off midpoint matches, but the tail shape does not). Reinterpreting the event directly in S1-S2 signal space (rather than total-quanta recoil energy + Gaussian resolution, the approach nearly every interpretation paper to date has used) shifts the most-likely recoil energy from **248 keV → 230 keV** (68% range 216–258 keV). For a benchmark 1 TeV endothermic inelastic DM fit, the corrected efficiency + S1-S2 treatment together lower the best-fit mass splitting by 15 keV and extend the 95% CL region from δ≈220 keV down to δ≈190 keV. The authors publish their simulated efficiency curve and event likelihood function for others to reuse. **Every exclusion/significance number currently tracked in this file or encoded in `lz-dark-sector-bridge` that assumes the published 248 keV efficiency curve and central value (essentially the entire 15+-mechanism model zoo below, including the 2612.13677 Feldman-Cousins benchmark table flagged as our regression-test reference in the 2026-12-10 entry above) is now built on a data treatment the original LZ collaboration's own simulation tooling does not reproduce.** This should be treated as a **top-priority re-validation item**, not just one more interpretation paper.
- **"IRIS: A Dark Matter Model from LZ Data via Agentic Amplitude Search", arXiv:2612.16001 (2026-12-10)** — An AI agent proposes on-shell DM-nucleon scattering amplitudes; a deterministic code fits each proposal's recoil spectrum against an approximate public-LZ-data likelihood. Best model (IRIS = "Inelastic Recoils from Interfering Scalars"): 156 GeV Dirac DM scattering into a state 170 keV heavier, with a scalar contact term interfering against two scalar exchanges (11 MeV, 91 MeV) producing a high-energy lobe at 200–260 keV (covering the candidate energy) and a low-energy lobe near 38 keV. Significance 2.9σ (2.5σ without the Gaussian charge-yield constraint); predicts ~2.5 recoils/tonne-year in xenon at 30–55 keV, a June-vs-December seasonal modulation ratio of ~7:1, and zero argon scattering. Sixteenth-plus distinct LZ-248-keV mechanism tracked since September, **and** a genuine "agent proposes physics, deterministic code validates" precedent directly analogous to our own `inelastic-dm-server`/`lz-dark-sector-bridge` design philosophy (cf. ADROIT, 2611.38197, logged 2026-12-03) — flag in both this file and `06_ai_agents_multiscale_physics.md`.
- **Tomar, "Solar Capture versus Direct Detection with a Light Mediator", arXiv:2612.21851 (CQUeST-2026-0806, 2026-12-14)** — Not LZ-248-keV-specific, but directly relevant to the relic-abundance↔direct-detection bridge: shows a light (≲ few tens of MeV) mediator weakens LZ/PICO-60 contact-interaction limits by orders of magnitude, while IceCube solar-capture limits (lower momentum transfer) weaken less — making IceCube the strongest constraint on isospin-violating couplings for m_χ ≳ 20 GeV even for spin-independent operators. **Publishes a public numerical tool** (github.com/tomarphysics/solar-dd-light-mediator) mapping which experiment gives the strongest limit across the (m_χ, m_mediator) plane for each operator — directly reusable as a cross-check dataset for any future "which experiment wins where" output from our cross-scale DM servers.

**Action items from this week:** (1) [TOP PRIORITY] re-derive or explicitly flag all `lz-dark-sector-bridge` exclusion/significance numbers that assume the pre-correction 248 keV efficiency curve, against Newstead & Dent's public S1-S2 likelihood (2612.25030); (2) add IRIS (2612.16001) as a new row (agentic-amplitude-search mechanism) in the still-pending mediator-comparison table; (3) evaluate Tomar's public solar-capture-vs-DD tool (2612.21851) as a candidate data source for a "strongest-experiment" map output.
