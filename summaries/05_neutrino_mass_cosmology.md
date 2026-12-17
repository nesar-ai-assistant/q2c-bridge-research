# Neutrino Mass & Cosmology: The Last Unknown in the Standard Model

**Last updated:** 2026-12-17

## 1. The Science

Neutrino oscillations prove neutrinos are massive, but oscillations only measure mass-squared differences. Cosmology provides the most sensitive probe of the **absolute neutrino mass scale** via its gravitational effect on structure formation.

### What We Know
- **Oscillation data**: Δm²₂₁ ≈ 7.5×10⁻⁵ eV², |Δm²₃₁| ≈ 2.5×10⁻³ eV²
- **Minimum Σmν**: ~0.06 eV (normal hierarchy) or ~0.10 eV (inverted hierarchy)
- **Cosmological upper bound**: Σmν < 0.064 eV (DESI DR2 + Planck CamSpec, 95% CL, ΛCDM). The inverted hierarchy is now decisively disfavored (Bayes factor K > 460).
- **DESI DR2 + Planck**: Normal ordering evidence is likelihood-dominated, not prior-dependent. Effective Majorana mass pushed to m_ββ ~ 3.3 meV.
- **KATRIN**: Direct kinematic limit m_νe < 0.45 eV (2024)

### The Massive Neutrino Effect on LSS
1. **Free-streaming**: Neutrinos with v ~ c suppress P(k) on scales k > k_fs ≈ 0.018 Ωm^(1/2) (mν/eV) h/Mpc
2. **Suppression factor**: ΔP(k)/P(k) ≈ -8 Ων/Ωm ≈ -8 Σmν/(93.14 h² Ωm) (linear theory, ~5% per 0.1 eV)
3. **Scale-dependent growth factor**: Growth is suppressed below the free-streaming scale
4. **Phase shift in BAO**: Neutrinos cause a small but measurable phase shift in the BAO signal

## 2. Bridging Topics

### 2.1 Particle Physics → Cosmology
- Neutrino mass hierarchy (normal vs inverted) → Different minimum Σmν → Different LSS signatures
- Dirac vs Majorana nature → Different cosmological implications via leptogenesis
- Sterile neutrino mixing → Additional N_eff and free-streaming effects

### 2.2 Laboratory ↔ Cosmological Constraints
| Measurement | Probe | Current Bound |
|---|---|---|
| Cosmology (Planck+BAO) | Σmν | < 0.12 eV |
| KATRIN | m_νe (kinematic) | < 0.45 eV |
| 0νββ | m_ee (Majorana) | < 0.036–0.156 eV |
| Oscillations | Δm² only | Minimum Σmν ≈ 0.06 eV |

### 2.3 Neutrino Mass × Dark Energy Degeneracy
- Σmν and w₀, wₐ are strongly degenerate in CMB + BAO analyses
- Breaking the degeneracy requires galaxy surveys (DESI, Euclid, LSST) + CMB lensing
- Critical for next-generation surveys to correctly account for both
- **NEW (2026-09):** Du et al. achieve 2.7σ positive neutrino mass measurement in CPL DE framework: Σm_ν = 0.098⁺⁰·⁰¹⁶₋₀.₀₃₇ eV (Sci. China Phys. Mech. Astron. 2026).
- **NEW (2026-09):** Interacting DE (IDE) models after DESI DR2 (arXiv:2606.05005): IDE models with Q ∝ ρ_de yield Σm_ν < 0.054 eV, in tension with oscillation minimum. Model dependence is critical.
- **NEW (2026-09):** CCBH model (matter → DE conversion via stellar collapse): positive Σm_ν < 0.149 eV (PRL, arXiv:2504.20338). Novel mechanism linking star formation history to neutrino mass inference.
- **NEW (2026-09):** Mass-varying neutrinos from inverse symmetron (arXiv:2606.07391): bare m_ν = 2.1 eV appears as effective 0.06 eV during coupled phase. May address H₀ tension.
- **NEW (2026-09):** Dark energy from neutrino interactions in Unimodular Gravity (arXiv:2606.28488): neutrino-scalar coupling generates dynamical DE at 2σ significance.
- **NEW (2026-10-24):** Geometry/growth split diagnostic (arXiv:2610.20977) — Introduces a genuinely new, physically motivated decomposition: Σmν^geo (sets H(z) for distances) vs. Σmν^growth (sets H(z) for perturbation evolution). Current data give both negative: Σmν^geo = -0.07±0.10 eV, Σmν^growth = -0.13+0.10/-0.12 eV, consistent with each other at 0.4σ (passing the ΛCDM null test). Forecasts with Advanced SO + DESI DR3 show the geometry channel alone could reject 0.058 eV at 3σ if the current central value persists. **High-priority tool to implement**: requires only splitting the Boltzmann-code H(z) calls between distance and perturbation sectors — directly actionable for our neutrino-mass module.
- **NEW (2026-10-24):** MaVaN pNGB phantom-crossing unification (arXiv:2610.10195) — A single canonical pseudo-Nambu-Goldstone scalar field drives late acceleration AND controls ν mass via exponential coupling; explains both the sub-minimum Σmν inference and the apparent phantom-divide crossing at z≈0.90 (w_φ stays ≥-1, no NEC violation). Unifies two of the biggest current DESI-era anomalies in one mechanism.
- **NEW (2026-10-24):** Sound-horizon-agnostic H0/Σmν forecast (arXiv:2610.31660) — Treats r_d as free to decouple H0 and Σmν inference from early-universe calibration; forward-looking target for LSST-Y1/DESI-DR3-era forecasting work in our neutrino module.

### 2.4 N_eff: Counting Relativistic Species
- Standard Model: N_eff = 3.044 (accounting for QED corrections, non-instantaneous decoupling)
- Any deviation → new physics: sterile neutrinos, dark radiation, early DE, modified gravity
- BBN + CMB provide complementary N_eff measurements at different epochs

## 3. Existing Computational Tools

### Boltzmann Solvers with Neutrino Support
| Code | Neutrino Treatment | Notes |
|---|---|---|
| **CLASS** | Exact (Boltzmann hierarchy) | Multiple mass states, N_eff |
| **CAMB** | Exact | Supports massive + massless species |
| **CONCEPT** | N-body with neutrino particles | Full nonlinear treatment |

### Emulators Including Neutrino Mass
| Emulator | Σmν Range | Other Extensions | Source |
|---|---|---|---|
| **GokuEmu** | 0–0.6 eV | w₀, wₐ, N_eff, αs | arXiv:2501.06296 |
| **EuclidEmulator2** | 0–0.15 eV | w₀, wₐ | Euclid Collaboration |
| **COMET v2** | Full range | RSD, EFT model | arXiv:2503.16160 |
| **CosmoPower** | Various | Neural net, differentiable | arXiv:2106.03846 |
| **OLÉ** | Any (online) | Auto-adapts to model | arXiv:2503.13183 |
| **νGAN** | 0–0.4 eV | 2D cosmic web generation | arXiv:2505.03936 |
| **Lyα forest emulator** | Including mν | Beyond-ΛCDM | UCL (2024) |

### Inference Frameworks
- **Cobaya** + CAMB/CLASS — standard MCMC pipeline
- **MontePython** + CLASS — alternative
- **CosmoSIS** — modular pipeline with neutrino support

## 4. MCP Server Opportunities

### Enhancement to existing servers
The `bbn-mcp-server` already handles N_eff. A CMB-focused MCP server could provide:
1. `predict_cmb_spectra(params_including_mnu)` — C_ℓ^TT, TE, EE with massive ν
2. `predict_pk(params, z, k_range)` — Matter P(k) with neutrino suppression
3. `compute_sigma8_mnu(params)` — σ₈ accounting for neutrino mass
4. `forecast_mnu_sensitivity(survey, probes)` — Fisher forecast for Σmν
5. `hierarchy_test(sigma_mnu, method)` — Can we distinguish NH from IH?

## 5. Key References

- Lesgourgues & Pastor, "Massive neutrinos and cosmology", Phys. Rept. 429 (2006) 307
- Du et al., "Cosmological preference for positive neutrino mass at 2.7σ", Sci. China Phys. Mech. Astron. (2026)
- Li et al., "Neutrino mass constraints in interacting DE models after DESI DR2", arXiv:2606.05005
- Croker et al., "Positive Neutrino Masses with DESI DR2 via Matter Conversion to DE", PRL (2026), arXiv:2504.20338
- Lattanzi & Gerbino, "Status of neutrino mass and mass hierarchy determination", Front. Phys. 5 (2018) 1
- DESI Collaboration, "DESI 2024 VII: Neutrino Masses", arXiv:2404.xxxxx
- Aker et al. (KATRIN), "Direct neutrino-mass measurement", Nature Physics 18 (2022) 160
- Brinckmann et al., "The promising future of a robust cosmological neutrino mass measurement", JCAP 01 (2019) 059
- Jimenez et al., "From Evidence to Evident: Decisive Cosmological Evidence for the Normal Neutrino Mass Hierarchy", arXiv:2606.18987 (K > 460 for NH from DESI DR2 + Planck; m_ββ ~ 3.3 meV)
- Erickcek et al., "Less isn't more: ν mass bounds robust to neutrino abundance changes", arXiv:2609.15970 (Bound shifts ≤ 0.004 eV under non-standard thermal histories)
- Asgari et al., "Mass-Varying Neutrinos from an Inverse Symmetron", arXiv:2606.07391 (MaVaN relaxes bound to Σmν < 0.16 eV)
- "Disentangling geometry & growth in cosmic neutrino mass constraints: a more physical split and diagnostic", arXiv:2610.20977 (2026-10-24)
- "Effective Neutrino Mass and Apparent Phantom Crossing" (MaVaN pNGB unifying ν mass + phantom crossing), arXiv:2610.10195 (2026-10-24)
- **NEW (2026-11-12):** Dutta, "Self-interacting dark matter and neutrino masses from MeV-scale lepton-number breaking", arXiv:2611.13617 — MeV-scale lepton-number-breaking scalar generates light-neutrino masses via inverse seesaw and simultaneously mediates self-interacting DM (pseudo-Dirac fermion); joint N_eff + SN 1987A + direct-detection constraints favor normal ordering. Template example of a joint DM-self-interaction/neutrino-mass-ordering bridge — relevant if we ever extend this summary's tool proposals to couple `hierarchy_test` with a DM self-interaction cross-section input.
- **NEW (2026-12-03):** Dai & Liao, "Testing Negative Effective Neutrino Mass Cosmologies with 21 cm Observations", arXiv:2611.41018 (2026-11-30) — Fisher-forecasts whether future 21cm surveys can distinguish the CMB+BAO-preferred "negative effective neutrino mass" cosmologies from the standard Σm_ν≈0.06 eV reference case, using two phenomenological extrapolation schemes to build representative negative-m_eff cosmologies with matched CMB/BAO predictions. Finds 21cm alone is degeneracy-limited between the three representative cosmologies and the reference, but extending to higher z and adding external CMB+BAO Gaussian priors improves separability. New entry in the "independent probe of the negative-Σmν tension" category (alongside FRBs, arXiv:2611.19416, tracked 2026-11-26) for the probe inventory in §5 above.
- **NEW (2026-12-03):** Ho, Garg & Avestruz, "hcd_priya: A High-Column-Density Absorber Emulator for Lyman-α Forest Cosmology", arXiv:2611.36689 (2026-11-26) — Public (`pip install hcd-priya`), JAX-differentiable neural emulator built on PRIYA simulations that jointly predicts HCD-class-dependent P1D templates (clean/LLS/subDLA/DLA) and absorber population statistics, pluggable into Cobaya or NumPyro-based cosmological likelihoods. Not neutrino-mass-specific, but directly relevant to the Lyman-α→neutrino-mass/WDM inference pipeline shared with keV sterile-ν constraints (`02_sterile_neutrinos.md` §2.2) — neglecting HCDs can bias the cosmological fit extracted from high-resolution P1D. Immediately usable public code; flag as a candidate dependency for a future Lyman-α-based MCP tool.
- **NEW (2026-12-17):** Giarè, Li, Di Valentino, Du, Sakstein & Zhang, "Back to Positive Neutrino Mass at Higher H₀?", arXiv:2612.25025 (2026-12-15), and Cheng, Di Valentino, Anchordoqui & Chluba, "A Varying Electron-Mass Solution to the H₀ and Neutrino-Mass Tensions", arXiv:2612.25042 (2026-12-15) — Companion papers giving the clearest mechanistic account yet of the "negative effective neutrino mass" preference seen in several CMB+DESI ΛCDM fits (cf. 2611.41018, logged 2026-12-03). A larger electron mass at recombination shortens the sound horizon and restores a *positive* Σm_ν preference (0.25$^{+0.10}_{-0.13}$ eV with curvature+SH0ES, zero excluded at 95% CL) by allowing DESI distances to accommodate both higher H₀ and larger ν mass simultaneously; Early Dark Energy, by contrast, keeps the preferred effective mass negative because it shifts the diffusion scale at fixed acoustic angle rather than shortening the sound horizon directly. Gaussian-equivalent joint tension with SH0ES + the normal-ordering lower bound: 3.5σ for EDE, 2.6-2.8σ for varying-m_e. **Action item**: any neutrino-mass tool reporting ΛCDM Σm_ν posteriors should now flag that a negative central value is a known, partially-explained artifact of recombination-physics assumptions (m_e, EDE) rather than evidence against neutrino mass — worth a short caveat box in this file's §2.3.
- **NEW (2026-12-17):** Wang, Wang & Zhang, "Cosmological Neutrino-Mass Constraints across Dark-Energy Parameterizations", arXiv:2612.09538 (2026-12-06), and Alam & Hossain, "Total neutrino mass bounds and evidence for dynamical dark energy: dependence on parametrization and supernova sample", arXiv:2612.16569 (2026-12-10) — Two independent systematic studies of how Σm_ν 95% upper limits shift across DE parametrizations (ΛCDM/wCDM/CPL/BA/EXP/JBP/LOG in the first; ΛCDM/CPL/PL/MPL in the second) using DESI DR2 + multiple SNe compilations. Limits range ~0.06-0.10 eV depending on model and SNe sample choice (~20-40% spread) — reinforces that Σm_ν bounds are fundamentally DE-model-dependent, not a single universal number. **Relevant for any `forecast_mnu_sensitivity`/`hierarchy_test` tool**: should expose the DE parametrization as an explicit input rather than hard-coding a ΛCDM-only bound.
- **NEW (2026-12-17):** García Escudero, Gluscevic, Bird, Newman & Rudie, "Testing Dynamical Dark Energy with the PRIYA-eBOSS Lyman-α Forest Likelihood", arXiv:2612.15935 (2026-12-10) — Uses the same PRIYA-eBOSS Lyα infrastructure flagged in the `hcd_priya` entry above to test DESI-preferred CPL dark-energy cosmologies via their predicted Lyα P1D(k,z) response, independent of BAO: constrains the DDE-response amplitude ε < 0.231 (68%)/0.572 (95%) against eBOSS DR14, disfavoring the strongest (Union3-based) DDE signal. A clean template for a **CMB/BAO-independent Lyα cross-check**, directly analogous to the DESI DR2 BAO+BBN+Lyα Σm_ν bound (Chebat et al., JCAP 2026-041) already the key methods-benchmark in this file — worth a combined subsection spanning this file and `03_modified_gravity_dark_energy.md` on "Lyα as an independent arbiter" given both DDE and Σm_ν tests now use the same underlying emulator pipeline.
