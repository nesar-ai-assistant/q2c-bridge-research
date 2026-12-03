# Sterile Neutrinos: The Particle↔Cosmology Bridge

**Last updated:** 2026-11-26

## 1. The Science

Sterile neutrinos are hypothetical neutral fermions that interact only through gravity and mixing with active neutrinos. They appear naturally in extensions of the Standard Model (e.g., seesaw mechanism) and are compelling because they simultaneously address:

- **Neutrino mass generation** (Type-I seesaw)
- **Dark matter** (keV-scale sterile ν)
- **Baryon asymmetry** (leptogenesis via GeV-scale sterile ν)
- **Short-baseline anomalies** (eV-scale, though increasingly disfavored)

### Mass Windows and Their Physics

| Mass Scale | Particle Physics Role | Cosmological Signature |
|---|---|---|
| **eV scale** | Reactor/accelerator anomalies | Extra N_eff, modified CMB, slight LSS suppression |
| **keV scale** | Warm dark matter candidate | Small-scale structure suppression, Lyman-α forest, X-ray line |
| **MeV–GeV scale** | Leptogenesis, heavy neutral leptons | Displaced vertices at LHC, modified BBN |
| **TeV+ scale** | Seesaw mechanism | Collider signatures, no direct cosmo effect |

## 2. Bridging Topics

### 2.1 eV-Scale Sterile ν + Cosmology (Most Active)

**Key recent results:**
- Cosmological search after DESI 2024 (arXiv:2501.10785): In w₀wₐCDM+Sterile, m_eff = 0.50⁺⁰·³³₋₀.₂₇ eV at ~2σ with CBS+DESY3 data. N_eff = 3.076⁺⁰·⁰¹¹₋₀.₀₁₇.
- The dark energy model strongly affects sterile ν constraints — highlighting the degeneracy between DE dynamics and neutrino physics.
- ΛCDM+Sterile alone is disfavored (ln B = -6.66 vs ΛCDM).
- **NEW (2026-09):** Ladeira et al. (arXiv:2606.21518, PRD 114) show that cosmological data do NOT generically exclude sterile neutrinos — only the fully thermalized limit is strongly disfavored. Dodelson-Widrow and different-temperature realizations remain viable with DESI DR2 + Planck data.
- **NEW (2026-09):** Kar & Singh (arXiv:2604.00062) develop analytic framework treating sterile ν as dynamical cosmological fluid with time-dependent EoS, going beyond constant ΔN_eff.
- **NEW (2026-09):** Chambyal et al. (arXiv:2604.14983): In 3+1 framework, DESI+CMB bound constrains sin θ₁₄ to 0.10–0.13 for vanishing |M_ee|. Inverted hierarchy ruled out under DESI+CMB.
- **NEW (2026-09):** GW standard sirens from 3G detectors (arXiv:2507.17315) can reach ~3σ preference for ΔN_eff > 0 in holographic DE model.
- **NEW (2026-10-24):** Partially thermalized eV-scale sterile ν in curved + dynamical DE cosmologies (arXiv:2610.10585) — Letting ΔN_eff and m_s vary independently (rather than full thermalization) pushes the viable effective sterile mass from ~0.11 eV (flat ΛCDM) to ~0.35 eV (non-flat w0waCDM), with ΔN_eff ≃ 0.24–0.36, well below the ΔN_eff≈1 fully-thermalized limit. Also finds a 2.8σ preference for open curvature (Ω_k≈0.0045) in these extended models. **Directly extends the DTS/DW taxonomy of 2606.21518 to curved + dynamical-DE backgrounds** — new axis to add to our scan tool's parameter grid.
- **NEW (2026-10-24):** Post-JUNO beta-decay/0νββ complementarity (arXiv:2610.15060) — Updated oscillation parameters (incl. first JUNO results) tighten the beta-decay bound on m_β, which in turn restricts the destructive-interference "escape hatch" that lets eV-scale sterile Majorana neutrinos evade 0νββ limits. Useful laboratory input for our exclusion-plane tool.

**Tools needed:** CAMB/CLASS with sterile ν, Cobaya/MontePython for MCMC, DESI + Planck + DES likelihoods.

### 2.2 keV Sterile ν Dark Matter

**Key recent results:**
- Lyα forest bounds via neutrino self-interactions (arXiv:2602.17821): Using modified CLASS with neural network emulator for mixing angle. Strongest observational constraints from eBOSS Lyα EFT + PRIYA likelihoods.
- Shi-Fuller mechanism revival (arXiv:2507.18752): Large lepton asymmetries L ≳ 0.5 open viable parameter space for m_s ≳ 10 keV with sin²(2θ) ≲ 10⁻¹⁴. Compatible with BBN and X-ray (NuSTAR, INTEGRAL/SPI) constraints.
- **NEW (2026-09-10):** Self-interacting sterile ν CDM via resonant production (arXiv:2609.04650): Entirely new production mechanism within a sterile sector (N₁–N₂ + singlet scalar ϕ). Resonant level-crossing converts thermal N₂ → N₁ DM. Bypasses all X-ray and active–sterile mixing constraints. Relic abundance scales as Y₁ ∝ g₁₂²g₂₂M_Pl/m₁.
- **NEW (2026-09-10):** MeV-gap sterile ν DM prospects (arXiv:2604.18674): Fisher forecast for future MeV γ-ray instruments detecting radiative and three-body decays. Fills the mass gap between keV X-ray and GeV collider searches.

**Tools needed:** Modified CLASS/CAMB for non-thermal distributions, N-body simulations with WDM transfer functions, X-ray spectrum fitting codes.

### 2.3 Sterile ν in N-body Simulations

**Key recent work:**
- N-body simulations with eV-scale sterile ν (arXiv:2501.16908): Modified Gadget-2 with linear response approach (LRA). Suppression up to 40% in P(k) for m_eff = 0.8 eV. Fitting formulae for power spectrum, halo mass function, pairwise velocity deviations.
- νGAN (arXiv:2505.03936): GAN-based emulator for neutrino mass effects on cosmic web, ~5% accuracy on P(k) to k ~ 0.5 h/Mpc.

### 2.4 Connection to Collider Physics (ArgoLOOM)

The ArgoLOOM paper (arXiv:2510.02426) explicitly uses sterile neutrinos as the BSM case study for cross-frontier analysis:
- Cosmological effects via CLASS (N_eff, LSS)
- Collider signatures via MadGraph5 (displaced vertices, heavy neutral leptons)
- Nuclear/DIS effects via kinematic mapping codes

## 3. Existing Computational Tools

### Particle Physics Side

| Code | Purpose |
|---|---|
| **MadGraph5_aMC@NLO** | Monte Carlo event generation for sterile ν production at colliders |
| **HNL tools (various)** | Heavy neutral lepton phenomenology, decay rates, branching ratios |
| **MARLEY** | Low-energy neutrino event generator for nuclear targets |
| **GLoBES** | Neutrino oscillation experiment simulation |
| **ParticlePhysics-MCP-Server** | PDG data lookup via MCP (github.com/uzerone) |

### Cosmology Side

| Code | Purpose |
|---|---|
| **CLASS** (with sterile ν module) | CMB + LSS power spectra with extra species |
| **CAMB** (with N_eff) | Same, alternative solver |
| **Gadget-2/4** (modified) | N-body with sterile ν via LRA |
| **MP-Gadget** | N-body with improved massive neutrino treatment |
| **Goku suite / GokuEmu** | 10-parameter emulator including N_eff (arXiv:2501.06296) |
| **COMET v2** | Galaxy clustering emulator with massive neutrinos (arXiv:2503.16160) |
| **CosmoPower** | Neural network emulator for CMB/LSS spectra |
| **OLÉ** | Online Learning Emulator for cosmological inference (arXiv:2503.13183) |

### BBN Connection

| Code | Purpose |
|---|---|
| **PRyMordial** | BBN with arbitrary ΔN_eff from sterile ν |
| **AlterBBN** | BBN with non-standard cosmologies |

## 4. MCP Server Opportunities

### Proposed: `sterile-neutrino-mcp-server`

**Tools to expose:**
1. `compute_sterile_relic_density(mass, mixing_angle, mechanism)` — Dodelson-Widrow, Shi-Fuller, etc.
2. `compute_neff_contribution(mass, mixing_angle, T_decoupling)` — ΔN_eff from thermalization
3. `predict_xray_flux(mass, mixing_angle, distance, exposure)` — Radiative decay signal for X-ray searches
4. `compute_lss_suppression(mass, delta_neff)` — Matter power spectrum suppression factor
5. `bbn_constraints(mass, mixing_angle)` — BBN-allowed parameter space
6. `collider_reach(mass, mixing_angle, experiment)` — LHC/FCC-ee sensitivity

**Cross-server queries:**
- BBN server: "What ΔN_eff is allowed by D/H?" → sterile ν server: "What mass/mixing gives that ΔN_eff?"
- CMB server: "What's the current Planck bound on N_eff?" → sterile ν server: "Map to mixing angle exclusion"

## 5. Key References

- Boyarsky et al., "Sterile neutrino Dark Matter", Prog. Part. Nucl. Phys. 104 (2019) 1 [arXiv:1807.07938]
- Adhikari et al., "A White Paper on keV sterile neutrino DM", JCAP 01 (2017) 025
- Gao, Zhang et al., "Cosmological search for sterile neutrinos after DESI 2024", arXiv:2501.10785
- Ladeira et al., "Are Cosmological Data Excluding Sterile Neutrinos or Only the Fully Thermalized Limit?", PRD 114 (2026) [arXiv:2606.21518]
- Kar & Singh, "Sterile Neutrinos as a Dynamical Cosmological Fluid", arXiv:2604.00062
- Parashari et al., "Lyα forest bounds on sterile ν via self-interactions", arXiv:2602.17821
- "Return of the Lepton Number: Shi-Fuller Mechanism", arXiv:2507.18752
- Zhang et al., "eV sterile ν in N-body simulations", arXiv:2501.16908
- ArgoLOOM paper: Bakshi et al., arXiv:2510.02426
- NOvA sterile ν search (dual-baseline, ν + anti-ν): arXiv:2609.08900 — no evidence, excludes IceCube-allowed regions
- Recoupled dark radiation with sterile ν self-interactions reconciling CMB–DESI: arXiv:2605.18716
- Neutrino mass variables in 3+2 framework: arXiv:2603.17689
- Chun, Kadota, Yun, "Self-Interacting Sterile Neutrino CDM: Resonant Production", arXiv:2609.04650
- Kashyap & Pandey, "Partially Thermalized eV-Scale Sterile Neutrinos in Dynamical Dark Energy and Non-Flat Cosmologies", arXiv:2610.10585 (2026-10-24)
- Bustamante & Liu, "Constraining tau-sterile neutrino mixing with high-energy astrophysical neutrinos", arXiv:2611.05170 (2026-11-05) — IceCube flavor-composition probe of |U_τ4|², the least-constrained mixing angle; current bound 0.88 (90% CL), projected 0.12–0.14 by 2050 with IceCube-Gen2/HUNT. Complementary cosmological-distance-oscillation channel vs. our server's terrestrial/BBN focus.
- **NEW (2026-11-26):** Liu, Seong, Sun & Yun, "TeV Gamma-Ray Transparency Bounds on Neutrinos and Axions", arXiv:2611.32905 (2026-11-25) — Combines LHAASO GRB 221009A spectrum with STeVECat EBL reconstruction to set new bounds on radiatively decaying sterile neutrinos, parameterized by the subdominant sterile fraction f_sterile=ρ_sterile/ρ_DM at recombination (10⁻²,10⁻⁴,10⁻⁶). Sensitive even to populations far below 1% of total DM, because decay photons accumulate over cosmological time. **New, X-ray-independent constraint axis** — `predict_sterile_nu_xray_line`-style tools should add a "TeV-transparency" exclusion curve alongside existing X-ray/NuSTAR/INTEGRAL lines.
- **NEW (2026-11-26):** Bertuzzo, Frigerio & Urrea, "Light on GeV-scale seesaw", arXiv:2611.30780 (2026-11-23) — Shows transition-dipole-coupled GeV-scale sterile neutrinos (N₁,N₂, required by oscillation data to number ≥2) open charged-lepton-pair decay channels from an off-shell photon, testable at T2K ND (m_N≲500 MeV) and SHiP (m_N≲5 GeV), giving a direct test of the minimal seesaw mechanism rather than just an EFT-level mixing bound.
- **NEW (2026-11-26):** Ondro & Samaras, "The formation of the first cosmic structures in hybrid Milgromian cosmology", arXiv:2611.03770 (MNRAS, accepted) — Combines an ~11 eV sterile neutrino (fitting the Planck third CMB peak as HDM) with MOND gravitational dynamics on an FLRW background; RAMSES+Phantom-of-RAMSES hydro sims show the hybrid νHDM+MOND model exceeds ΛCDM's late-time P(k) on all collapsing scales. Unusual sterile-ν↔modified-gravity cross-bridge paper — tag in both this file and `03_modified_gravity_dark_energy.md`.
- Pierre Auger Collaboration, "A search for sterile neutrinos at ultrahigh energies at the Pierre Auger Observatory", arXiv:2611.06284 (2026-11-05) — MeV–100 MeV Earth-skimming τ-lepton search; also derives superheavy-DM-decay-sourced sterile-ν constraints. Different mass regime than our keV–MeV server default grid.
- **NEW (2026-12-03):** Tran, "A muon matter potential tightens nucleosynthesis bounds on lepton flavor asymmetries", arXiv:2611.37933 (2026-11-27) — Muon matter potential (previously neglected in flavor-evolution calculations) tightens the He-4-derived bound on μ/τ lepton asymmetries by ~10× for normal ordering, and as a direct consequence **lowers the allowed X-ray mixing-angle mass ceiling for ν_μ-mixed sterile dark matter from ~50 keV to ~18 keV**. Concrete, quantitative update to apply to `sterile-nu-bbn-server`'s exclusion-plane default grid — see cross-reference in `01_bbn_bridging.md`.
- **NEW (2026-12-03):** Kuß, Sagunski & Schmitt, "Sterile neutrino dark matter and gravitational waves in a supercooled Universe", arXiv:2612.02636 (2026-12-01) — Classically-conformal U(1)_B-L extension: electroweak scale generated dynamically via radiative symmetry breaking, producing a supercooled first-order phase transition. Sterile-ν DM is then populated by post-reheating Z′-mediated freeze-in at O(10⁻²–10⁻¹) gauge coupling — orders of magnitude larger than the ~10⁻¹⁰ typically required in standard Z′ freeze-in scenarios — with a correlated gravitational-wave background, though only a small part of the DM-viable region is GW-observable. New candidate production mechanism (alongside Dodelson-Widrow/Shi-Fuller/resonant-level-crossing, §2.2) worth adding to the sterile-ν mechanism menu.
- **NEW (2026-12-03):** Yin, Fujita, Ezoe & Ishisaki, "Searching for Dark Matter Lines in the Public XRISM Archive and Prospects", arXiv:2612.00367 (2026-11-30) — First systematic XRISM archival sterile-ν/ALP X-ray-line search: 211 Resolve pointings (28.1 Ms) + 204 Xtend pointings (25.0 Ms), double-narrow-line method, exact Poisson likelihood with look-elsewhere correction. No line found for m=3.8–23.6 keV; sin²2θ ≲ (3×10⁻¹³–3×10⁻¹¹) at m=7–20 keV, within 2–3× of XMM/NuSTAR/eROSITA limits for the same halo model. Identifies a low-extinction "Milky-Way dark window" where a dedicated 1 Ms exposure would carry 2.5× the information of the entire current archive at m≈8–16 keV. **Directly updates the comparison dataset for `predict_sterile_nu_xray_line`** — the most complete public XRISM sterile-ν search to date.
