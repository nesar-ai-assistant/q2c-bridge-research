# Big Bang Nucleosynthesis: Bridging Nuclear/Particle Physics and Cosmology

**Last updated:** 2026-12-17

## 1. The Science

Between ~1 second and ~20 minutes after the Big Bang, the universe ran a nuclear reactor. The primordial abundances of light elements (⁴He, D, ³He, ⁷Li) depend on:

- **Baryon density** Ω_b h² — how much ordinary matter exists
- **Extra relativistic species** ΔN_eff — any light particle beyond the 3 SM neutrinos (dark radiation, sterile states, axions)
- **Neutron lifetime** τ_n — sets the n/p ratio at weak freeze-out; currently shows a ~10s discrepancy ("bottle vs beam" puzzle)
- **Nuclear reaction rates** — especially d(p,γ)³He, measured by LUNA collaboration

### Key Open Problems

1. **Lithium Problem**: BBN predicts ⁷Li/H ~3× higher than the observed Spite plateau. Status: unsolved since 1982.
2. **Bottle vs Beam Neutron Lifetime**: τ_bottle ≈ 878.4s vs τ_beam ≈ 888.0s. A ~10s discrepancy with >4σ significance.
3. **Dark Radiation / N_eff**: Planck measures N_eff = 2.99 ± 0.17. BBN is sensitive to any extra relativistic species at T ~ 1 MeV.
4. **Concordance**: BBN + CMB agree on Ω_b h² — a spectacular success that constrains new physics at t ~ 1s.

## 2. The Particle↔Cosmology Bridge

BBN is the premier example of particle/nuclear physics constraining cosmology:

| Particle/Nuclear Input | Cosmological Observable |
|---|---|
| Neutron lifetime τ_n | ⁴He abundance Y_p |
| ΔN_eff (sterile ν, axions, dark photons) | Y_p, D/H |
| Nuclear cross sections (LUNA, n_TOF) | All primordial abundances |
| Baryon asymmetry η | D/H, ⁷Li/H |
| BSM particles decaying during BBN | Non-standard abundance patterns |
| Grand unification (varying α, G_N) | Shifted freeze-out, modified rates |

### Specific Bridging Questions

- **Sterile neutrinos**: If ΔN_eff > 0 from a sterile ν, how does that shift Y_p and D/H? What mass/mixing parameters are allowed?
- **Early Dark Energy**: Does EDE at T ~ MeV modify the expansion rate enough to shift BBN predictions? (arXiv:2512.11163)
- **Varying constants**: If α or G_N changed since BBN, primordial abundances shift — constrains GUT-scale physics.
- **Probing unification scenarios**: PRyMordial extended to predict BBN abundances under varying fundamental constants (arXiv: Phys. Rev. D 2024).

## 3. Existing Computational Tools

### BBN Codes

| Code | Language | Features | Status |
|---|---|---|---|
| **PRyMordial** | Python | Full 63-reaction network, BSM extensions, precision N_eff | Active, GPL-3.0 |
| **PArthENoPE** | Fortran/Python | 100+ reactions, error propagation, web interface | Active, ~96 citations |
| **AlterBBN** | C | Fast, includes non-standard cosmologies, decaying particles | Active |
| **PRIMAT** | Mathematica | High-precision nuclear network, 423 reactions | Active |
| **ACROPOLIS** | Python | Photodisintegration from late-decaying BSM particles | Active |
| **linx** | Python/JAX | Differentiable BBN, gradient-based inference | Recent (2024) |

### Related Cosmological Codes

| Code | Purpose |
|---|---|
| **CLASS** / **CAMB** | CMB power spectra, Ω_b h² from CMB |
| **Cobaya** / **MontePython** | MCMC inference framework |
| **CosmoMC** | Parameter estimation |

### MCP Server (Existing)

- **[bbn-mcp-server](https://github.com/nesar/bbn-mcp-server)** — Built on PRyMordial. Tools: `compute_abundances`, `scan_baryon_density`, `scan_neff`, `scan_neutron_lifetime`, `fit_baryon_density`, plus plotting tools. Port 8003.

## 4. What's Missing / Opportunities for MCP Development

1. **BBN + CMB joint analysis server**: Connect bbn-mcp-server with a CMB server (CLASS-based) for joint Ω_b h² inference
2. **BSM BBN extensions**: Add tools for decaying particle scenarios (ACROPOLIS integration), varying constants
3. **Nuclear rate uncertainty propagation**: Monte Carlo over LUNA/n_TOF rate uncertainties
4. **Gradient-based inference**: Leverage linx (JAX-based differentiable BBN) for fast parameter estimation

## 5. Key References

- Burns, Tait & Valli, "PRyMordial: the first three minutes", EPJC 84 (2024) 86 [arXiv:2307.07061]
- Burns et al., "Inside the Black Box of BBN: Sensitivity Atlas", arXiv:2603.22414 (77-parameter atlas using PRyMordial + LBT He-4 data)
- Dreyer & Martins, "Probing Unification Scenarios with BBN", arXiv:2604.04870 (PRyMordial + GUT varying couplings)
- Schöneberg, "What could an emerging BBN discrepancy be hinting at?", arXiv:2607.20635 (~3.1σ D/H tension with PRIMAT; vEDE proposed)
- "BBN & WIMP Freeze-Out as Probes of Yukawa Cosmology", arXiv:2608.09390 (BBN + DM relic abundance as complementary MG probes)
- Gariazzo et al., "PArthENoPE revolutions", CPC 271 (2022) 108205
- Pitrou et al., "PRIMAT", Physics Reports 754 (2018) 1-66
- Hufnagel et al., "ACROPOLIS", JCAP 11 (2021) 032
- Giovanetti et al., "Insights for Early Dark Energy with BBN", arXiv:2512.11163
- Fields, "Big Bang Nucleosynthesis", Ann. Rev. Nucl. Part. Sci. 61 (2011) 47
- Cyburt et al., "Big Bang Nucleosynthesis: Present status", Rev. Mod. Phys. 88 (2016) 015004
- Feng et al., "Constraints of BBN and Cosmological Observations on varying Higgs VEV", PRD (2026), arXiv:2609.18168 (1.58% Higgs VEV uplift reconciles EMPRESS He-4, D/H, and Li; 0.2% uplift partially solves Li problem)
- Saravanan et al., "Big Bang For Your Helium Buck", arXiv:2609.13140 (LBT primordial He enables BBN-agnostic CMB inference; independent neutron lifetime test)
- Erickcek et al., "Less isn't more: ν mass bounds robust to neutrino abundance changes", arXiv:2609.15970 (Post-BBN photon injection shifts Σmν by ≤0.004 eV)
- **NEW (2026-10-08):** Poulin, Froustey, Pitrou & Smith, "What could an emerging BBN discrepancy be hinting at?", arXiv:2607.20635 — Emerging ~2σ D/H tension with SBBN at Planck ωb; rises to ~3σ in EDE. Proposes "very early dark energy" (vEDE) at T~0.03 MeV: ΔH/H = 0.087±0.037. Hints at new scalar field during BBN. **Key implication for MCP server**: implement vEDE parameterization as a BBN extension.
- **NEW (2026-10-08):** BBN constraints under extended gravitational dynamics, arXiv:2607.17252 — Systematic BBN constraints on four MG models; merges with Planck + DESI.
- **NEW (2026-10-24):** EMPRESS Y_P deficit, arXiv:2610.29069 — Primordial helium Y_P = 0.2402±0.0040 sits >1σ *below* SBBN, mirroring the D/H excess (2607.20635) in the opposite direction. Combined with D/H + Planck ωb this gives a ~2σ hint of non-zero electron-neutrino degeneracy. Authors show non-unitary thermal neutrino mixing can explain the He-4 deficit while leaving D/H untouched. **The BBN anomaly landscape is now bidirectional** — any future MCP extension should attempt a joint D/H + Y_P fit rather than treating the two abundances independently.
- **NEW (2026-10-24):** Self-interacting secluded DM thermalization, arXiv:2610.21817 — Inflaton-decay-produced scalar DM that thermalizes internally via self-scattering predicts a distinct dark-radiation (ΔN_eff) signature at BBN/CMB; another concrete "extra light species at BBN" scenario for the N_eff scan tool.
- **NEW (2026-10-24):** Stiff axion field and cosmic birefringence, arXiv:2610.27082 — Yet another candidate "extra scalar active pre-BBN" alongside vEDE; worth tracking as the pre-BBN-scalar-field literature grows.
- **NEW (2026-11-05):** Thirty years of primordial deuterium abundances: provenance-aware reanalysis, arXiv:2611.02289 — 957-entry, 247-publication database of D/H values (1994–2026) finds only ~16 effectively-independent absorbers (inverse-Herfindahl measure) behind the modern consensus D/H≈2.5×10⁻⁵; 80% of published entries are reused/compiled rather than new determinations. Central value is robust, but claimed compilation-level precision is inflated. **Same root issue as the LBT-vs-EMPRESS He-4 tension (2026-11-01 update)**: BBN "measurement precision" claims need a provenance/independence check before being fed into tension analyses.
- **NEW (2026-11-05):** The Cosmology of Hawking Axions, arXiv:2611.05747 — PBH evaporation → early matter domination → axion dark radiation; another concrete "extra relativistic species near BBN" production channel, alongside vEDE, stiff-axion birefringence, and self-interacting secluded DM already tracked.
- **NEW (2026-11-12):** Long-lived MeV-scale bound-state dark matter alleviates the ⁷Li tension, arXiv:2611.07852 — Unstable MeV-scale DM bound states feed both thermal and non-thermal BBN; lifetime window 100 s ≲ τ ≲ 10² s resolves the ⁷Li problem while remaining consistent with D/H and ⁴He, provided non-thermal nucleosynthesis effects are included. **Gap identified**: `bbn-mcp-server` currently has no ⁷Li-specific scenario/tool (only D/H and He-4 tension tracking) — this paper gives a concrete worked mechanism to template a `check_7li_tension` tool against.
- **NEW (2026-11-26):** Ovchynnikov, "The cosmological lithium problem and how decaying relics still solve it", arXiv:2611.26691 (CERN-TH-2026-305) — Systematically rules out most previously-proposed ⁷Li solutions against precision D/H + ⁴He + N_eff, then identifies a narrow surviving window: relics with lifetimes of a few hours decaying mostly to ν̄_e (~100 MeV) plus e/γ — gauge bosons of L_e−L_τ or B−3L_e, HNLs with dipole coupling or ν_τ mixing (few hundred MeV), and lepton-number-carrying evaporating Q-balls. Predicts ΔN_eff shift up to ~2.5× the Simons Observatory sensitivity, testable via a future Galactic supernova. **Now two independent surviving ⁷Li mechanisms are on record** (this + 2611.07852) — enough to justify building `check_7li_tension(mechanism, params)` as a genuine multi-scenario tool rather than a single-paper stub.
- **NEW (2026-11-26):** Ovchynnikov & Syvolap, "Heavy neutral leptons beyond the BBN bound: probing the lepton asymmetry of the Universe", arXiv:2608.10123 (v3, updated 2026-11-12) — HNLs with τ≳0.02s are normally BBN-excluded independent of coupling (decay mesons convert p→n faster than reverse, overproducing ⁴He). Shows a large lepton-flavor asymmetry lets a Dirac HNL evade this: asymmetric π⁺/π⁻ production from N/N̄ decay restores standard n/p while keeping ΔN_eff small, opening m_ℓ+m_π ≲ m_N ≲ 1 GeV, τ_N ≲ 1s — much of it reachable by SHiP. A genuine three-way bridge (BBN + CMB + accelerator discovery) for constraining the primordial lepton asymmetry; relevant to any future `bbn-mcp-server` lepton-asymmetry/ξ scan tool.
- **NEW (2026-11-26):** "Neutron lifetime puzzle and Dicke coherence in spontaneous decays", arXiv:2611.29328 — Shows collective/Dicke-superradiant mechanisms cannot resolve the beam-vs-bottle neutron lifetime discrepancy in any regime, including the pre-BBN plasma (e± collisional dephasing enforces thermal detailed balance, excluding the proposed Koch-Hummel excited-neutron scenario). A clean negative result worth citing whenever `bbn-mcp-server`/`scan_neutron_lifetime` users ask about "new neutron physics" explanations for the lifetime puzzle.
- **NEW (2026-12-03):** Froustey & Pitrou, "Charged-lepton asymmetries reshape neutrino flavor evolution in the early Universe", arXiv:2612.02366 — Shows charged-lepton (electron/muon) asymmetries, previously neglected, have a mean-field contribution to neutrino oscillations that strongly delays and alters flavor conversion in the MeV era even when small. Introduces a consistent multi-momentum treatment of lepton asymmetries through the pre-BBN epoch, shifting the preferred directions in flavor-dependent-asymmetry parameter space. **Upgrades the physics baseline for any lepton-asymmetry/ξ scan tool** (cf. the HNL lepton-asymmetry bridge, arXiv:2608.10123, tracked 2026-11-26) — a naive single-momentum treatment would now be known-incomplete.
- **NEW (2026-12-03):** Tran, "A muon matter potential tightens nucleosynthesis bounds on lepton flavor asymmetries", arXiv:2611.37933 — Companion mechanism: the muon matter potential (also previously neglected) locks neutrino flavors until T≈5 MeV. For normal mass ordering this tightens the He-4 bound on equal-and-opposite μ/τ lepton asymmetries by ~10×, and propagates through to **sterile-neutrino dark matter X-ray constraints**: the allowed mixing mass ceiling for ν_μ-mixed sterile DM drops from ~50 keV to ~18 keV. A genuine, quantitative BBN↔sterile-ν-X-ray bridge result — flag for `sterile-nu-bbn-server`'s exclusion-plane tool (see `02_sterile_neutrinos.md`). **Status (2026-12-10): still not wired into the server — two cycles open now.**
- **NEW (2026-12-10):** Shayan Arani, Fuller & Qian, "The History of Entropy: Primordial Black Hole Mischief?", arXiv:2612.10409 — Uses the BBN D/H entropy-per-baryon anchor jointly with the CMB acoustic-peak anchor to constrain evaporating PBHs (M_i ~ 5×10⁵–5×10⁸ g) adding post-inflation entropy between the EW transition and BBN. Planck's ΔN_eff ≤ 0.2 already bounds the initial entropy fraction α ≳ 2×10⁻⁴–5×10⁻⁵ (mass-dependent), tightening ~30% with Simons Observatory; identifies a parameter window where the QCD transition itself is matter-dominated. Concrete α(M_PBH) numbers to check against any future non-standard-expansion-history BSM scenario in `bbn-mcp-server`/`sterile-nu-bbn-server`.
- **NEW (2026-12-10):** Weitz, "Thermal axion production at strong coupling", arXiv:2612.13828 — First holographic (AdS/CFT) calculation of the hot-axion interaction rate through the QCD crossover, where perturbative thermal field theory is unreliable; finds the strong-coupling treatment *reduces* the axion ΔN_eff contribution relative to standard perturbative estimates. A methods-level correction rather than a new exclusion — worth flagging as a caveat wherever this repo's notes cite perturbative hot-axion ΔN_eff benchmarks.
- **Gap still open (flagged 2026-11-12, restated 2026-12-03/10):** `bbn-mcp-server` (now `nesar/bbn-server`) has no dedicated ⁷Li scenario/tool, despite a now-substantial literature of distinct ⁷Li-tension resolution mechanisms tracked across prior cycles (decaying relics — arXiv:2611.26691; bound-state DM + non-thermal nucleosynthesis — arXiv:2611.07852; HNL lepton asymmetry — arXiv:2608.10123). No new ⁷Li papers appeared this week, but the three-cycle-old gap remains unaddressed in the server code.
- **NEW (2026-12-17):** Ovchynnikov, "Neutrino self-refraction erases flavor imbalances before big bang nucleosynthesis", arXiv:2612.23136 (CERN-TH-2026-351, 2026-12-14) — Dense-neutrino-gas self-refraction (pair conversion driven by anisotropic-momentum instabilities) erases most pre-BBN flavor imbalance by photon temperatures 0.2–1 MeV, removing the imbalance as a free degree of freedom for non-standard cosmologies (late reheating, dark sectors coupled exclusively to the ν₃ mass eigenstate) to exploit. **This tightens, rather than opens, the BSM-BBN parameter space** relative to treatments (including the charged-lepton-asymmetry and muon-potential results above, arXiv:2612.02366/2611.37933) that assume a freely-evolving flavor imbalance — any future lepton-asymmetry scan tool should treat the imbalance as self-erasing by default rather than as an independent free parameter, unless the scenario specifically regenerates it below T~0.2-1 MeV.
- **NEW (2026-12-17):** Two independent scalar-induced-GW papers probing the pre-BBN expansion history: "Scalar-Induced Gravitational Waves Across a Kination-Radiation Transition", arXiv:2612.17525 (2026-12-10), and "Scalar-induced gravitational waves as a probe of the pre-BBN expansion history: a LISA forecast", arXiv:2612.23430 (2026-12-14). Both use the SIGW spectrum as an independent (non-BBN-abundance) handle on kination-to-radiation or other non-standard pre-BBN expansion histories, complementing the PBH-entropy paper (2612.10409, logged 2026-12-10) in the same "what happened before BBN" thread — the LISA forecast gives a concrete near-future falsifiability window for any `bbn-mcp-server`/`sterile-nu-bbn-server` non-standard-expansion-history scenario.
