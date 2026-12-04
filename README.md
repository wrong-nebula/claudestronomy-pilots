# Claudestronomy Pilots — Live Sky Findings & Multi-Wave GPU Autoresearch

Observational findings, multi-year TESS QLP FFI confirmations, real-sky benchmarks, and multi-wave GPU autoresearch results across public NASA TESS, ExoFOP-TESS, Gaia DR3, ZTF, and NEOWISE archival data.

> **Repository scope:** This repository publishes **verified observational findings, diagnostic figures, machine-readable result tables, independent audit reports, and real-sky benchmark results only**. All candidate metrics were cross-checked against ExoFOP-TESS (TOIs & CTOIs), NASA Exoplanet Archive (`pscomppars`), Gaia DR3, and SIMBAD.

---

## Summary of Headline Findings (Pilots + Wave 1 + Wave 2)

1. **Five completely unlisted TESS planet candidates (`4 / 4` top targets independently confirmed across 2019–2026 TESS QLP FFI sectors):**
   - **`TIC 191446688`** (`98.5 ly`, `Tmag = 8.86`, `~2.2 R⊕`, `T_eq ≈ 429 K`, `RUWE = 1.03`, `RV_err = 0.14 km/s`): Confirmed in **2025 Sector 89** (`k = 100`, `SNR = +7.07`, depth `+636.9 ppm` matching 2019 `+643.6 ppm` within `1%`), locking a 6.1-year ephemeris at **`P = 21.87515 d`** (`Stacked QLP SNR = +10.80`).
   - **`TIC 292547242`** (warm sub-Saturn `~7.8 R⊕`, `P(target) = 1.000`, `RUWE = 0.95`): Confirmed across **9 QLP sectors spanning 7.0 years (`2019–2026`)** with **`27 / 28` transits detected** (`Stacked QLP SNR = +27.78`, `P = 7.13925 d`).
   - **`TIC 459928783`** (`P = 11.06681 d`, `Stacked QLP SNR = +12.08` across 11 sectors, `2019–2024`) and **`TIC 138588540`** (`P = 47.804 d`, `8:5` MMR outer candidate in `TOI-1434`).
2. **Eleven solved ExoFOP period aliases / duotransits (Wave-2 Track 3B-Full, `111 / 154` screened, `27` harmonic/beat traps auto-rejected):**
   - Includes **5 brand-new duotransit / single-transit period solutions** (`TOI-4317.01` `14× → 25.5916 d`, `TOI-6076.01` `26× → 27.7144 d`, `TOI-1861.01` `11× → 67.5011 d`, `TOI-6249.01` `22× → 49.6365 d`, `TOI-6671.01` Planet Hunters single transit `→ 20.8695 d`), plus multi-sector QLP confirmation of **`TOI-4361.01`** (`28× → 26.4794 d`, `5 / 5` epochs, `SNR = +18.29`) and **`TOI-4191.01`** (`33× → 22.5108 d`).
3. **Differentiable Nonlinear 3D TPF Transit De-Blender breakthrough (Wave-2 Track 2B, `24` GPU configs on `N = 31` real TPFs):**
   - `nl3d_gau_stu3_bg0` achieved **`0.0%` NEB false-positive rate** (`Mean NEB P(tgt) = 0.0000`, down from `50.0%` on static PRF), while `nl3d_emp_stu3_bg2` pushed **`ROC-AUC = 0.7875`** (`+0.044` above static Empirical PSF `0.7438`) with **`100.0%` Crowded CP recovery**.
4. **White Dwarf Planetary-Debris Autoresearch & Occurrence Upper Limit (Pilot 2 + Wave-1 Track 4 + Wave-2 Track 4B):**
   - Calibrated **`< 1.11%` (95% CL)** occurrence upper limit across **300 bright northern Gaia DR3 white dwarfs** (`277` effective WDs, `0/10` standard-WD FPR).
   - GPU asymmetric-debris BLS + sawtooth matched-filter boosted live WD debris recall from **`42.9% → 71.4%` (`5 / 7` published WDs)** at **`100%` precision**, `F1 = 0.8333`, and **`0.0%` Std-WD & CV FPR**.
5. **New Discovery Tracks — Monotransits/Exocomets (`34` hits) & O−C TTV Anomalies (`49` hits) + Audit-Clean Multimodal Vetter:**
   - **Track 5:** Screened `104` bright K/M dwarfs → **`34` vetted monotransit / shark-fin exocomet candidates** (`RUWE <= 1.4`, `P(tgt) >= 0.50`).
   - **Track 6:** Screened `106` bright multi-sector TOIs → **`49` significant TTV anomalies** (`N >= 6`, `dBIC >= 12`, `RMS >= 8 min`), including **4 multi-track cross-hits** (`TIC 456260074`, `TIC 279741379`, `TIC 428673146`, `TIC 397362481`).
   - **Track 1B (Zero-Peeking Audit-Clean Gaia-Set Transformer, `150` GPU trials):** OOF-selected Top-5 Ensemble achieved **`Blind Brier = 0.1126`** (`AUC = 0.8711`), beating both Raw Analytic (`0.2037`, **`-44.7%`**) and Temp-Scaled Analytic (`0.1620`, **`-30.5%`**) without touching the holdout during selection.

---

## 1. Forensic 2019–2026 Multi-Sector QLP Confirmations (`4 / 4` Confirmed)

Full forensic dossiers & Gaia DR3 dilution proofs: [`findings/forensic_qlp_confirmations/forensic_discovery_dossiers.md`](findings/forensic_qlp_confirmations/forensic_discovery_dossiers.md)

| TIC ID | External Status | Refined Period (d) | QLP Baseline | Stacked QLP SNR | Highlight |
| ---: | :--- | ---: | :--- | ---: | :--- |
| **191446688** | **Unlisted** (`0` TOI / `0` CTOI) | **21.87515** | `6.1 yr` (`2019–2025`) | **`+10.80`** (`3/3`) | `98.5 ly`, `Tmag = 8.86`, `~2.2 R⊕`, **2025 Sector 89 (`k=100`) confirmed at `+7.07σ`** (`+636.9 ppm` vs `+643.6 ppm` in 2019) |
| **292547242** | **Unlisted** (`0` TOI / `0` CTOI) | **7.13925** | `7.0 yr` (`2019–2026`, `9` sectors) | **`+27.78`** (`27/28`) | Warm sub-Saturn `~7.8 R⊕`, `P(tgt) = 1.000`, `20/28` individual transits `>= 4.0σ` (up to `+9.66σ` in 2026) |
| **459928783** | **Unlisted** (`0` TOI / `0` CTOI) | **11.06681** | `5.0 yr` (`2019–2024`, `11` sectors) | **`+12.08`** | Sub-Neptune candidate (`13/22` epochs `>= 2.5σ`) |
| **334632624** (`TOI-4361.01`) | ExoFOP `741.42 d` (`28×` alias) | **26.4794** | `6.0 yr` (`2019–2025`, `5` sectors) | **`+18.29`** (`5/5`) | Bright `Tmag = 8.67`, solves `28×` duotransit alias across all `5/5` epochs |

| `TIC 191446688` (`98.5 ly`, `P = 21.875 d`) | `TIC 292547242` (`P = 7.139 d`, `27/28` transits) |
| :---: | :---: |
| ![TIC 191446688 Forensic Dossier](findings/forensic_qlp_confirmations/forensic_TIC_191446688.png) | ![TIC 292547242 Forensic Dossier](findings/forensic_qlp_confirmations/forensic_TIC_292547242.png) |
| ![TIC 191446688 Vetting Card](findings/forensic_qlp_confirmations/card_TIC_191446688.png) | ![TIC 292547242 Vetting Card](findings/forensic_qlp_confirmations/card_TIC_292547242.png) |

---

## 2. Wave-2 7-Track GPU Discovery & Autoresearch Results

Full Wave-2 summary & machine-readable tables: [`findings/wave2_autoresearch/WAVE2_SUMMARY.md`](findings/wave2_autoresearch/WAVE2_SUMMARY.md) · [`wave2_state.json`](findings/wave2_autoresearch/wave2_state.json)

### 2A. Track 3B-Full — ExoFOP Period-Alias / Duotransit Solutions (`11` Solved, `27` Traps Rejected)

Machine-readable table: [`findings/wave2_autoresearch/track3b_full.json`](findings/wave2_autoresearch/track3b_full.json)

| TIC | TOI | ExoFOP P (d) | Solved P (d) | Ratio | Depth (ppm) | SNR | FPP v2 | FPP W1 | P(tgt) |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 422914082 | **TOI-4317.01** | 358.28 | **25.5916** | `14.00×` | 1,904 | 16.2 | `0.031` | `0.045` | `0.812` |
| 308301091 | **TOI-6076.01** | 720.57 | **27.7144** | `26.00×` | 1,520 | 11.3 | `0.062` | `0.049` | `0.997` |
| 323295479 | **TOI-1861.01** | 742.51 | **67.5011** | `11.00×` | 8,279 | 66.9 | `0.068` | `0.140` | `1.000` |
| 456260074 | **TOI-6249.01** | 1,092.00 | **49.6365** | `22.00×` | 1,621 | 21.0 | `0.078` | `0.088` | `0.944` |
| 53843023 | **TOI-6671.01** | 100.00 *(single)* | **20.8695** | `4.79×` | 1,047 | 7.4 | `0.080` | `0.070` | `1.000` |
| 334632624 | **TOI-4361.01** | 741.42 | **26.4794** | `28.00×` | 493 | 11.5 | `0.079` | `0.182` | `0.975` |
| 167905035 | **TOI-4191.01** | 742.86 | **22.5108** | `33.00×` | 413 | 9.9 | `0.100` | `0.052` | `1.000` |

| `TOI-4317.01` (`14× → 25.59 d`) | `TOI-6076.01` (`26× → 27.71 d`) |
| :---: | :---: |
| ![TOI-4317.01 solved alias](findings/wave2_autoresearch/figures/track3b/TIC_422914082_TOI_4317.01_P25.59d.png) | ![TOI-6076.01 solved alias](findings/wave2_autoresearch/figures/track3b/TIC_308301091_TOI_6076.01_P27.71d.png) |
| `TOI-1861.01` (`11× → 67.50 d`) | `TOI-6249.01` (`22× → 49.64 d`) |
| ![TOI-1861.01 solved alias](findings/wave2_autoresearch/figures/track3b/TIC_323295479_TOI_1861.01_P67.50d.png) | ![TOI-6249.01 solved alias](findings/wave2_autoresearch/figures/track3b/TIC_456260074_TOI_6249.01_P49.64d.png) |

### 2B. Track 2B — Differentiable Nonlinear 3D TPF Transit De-Blender (`N = 31` Real TPFs)

Machine-readable grid: [`findings/wave2_autoresearch/track2b_nonlinear_3d_tpf.json`](findings/wave2_autoresearch/track2b_nonlinear_3d_tpf.json)

| Mode | Mean CP P(tgt) | Mean NEB P(tgt) | Crowded CP Rec | TOI-125/700 Rec | ROC-AUC | NEB FPR |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `static_gaussian_prf` *(baseline)* | 0.6758 | 0.2693 | 57.1% | 100.0% | 0.7188 | 50.0% |
| `static_empirical_psf` *(Wave-1 best)* | 0.6689 | 0.2674 | 64.3% | 100.0% | 0.7438 | 50.0% |
| **`nl3d_gau_stu3_bg0`** *(lowest FPR)* | 0.6621 | **0.0000** | 64.3% | 100.0% | 0.6729 | **0.0%** |
| **`nl3d_emp_stu3_bg2`** *(highest AUC & Rec)* | **0.9766** | 0.4903 | **100.0%** | 100.0% | **0.7875** | 50.0% |

### 2C. Track 5 (Monotransits & Exocomets) & Track 6 (O−C TTV Anomalies)

Machine-readable catalogs: [`track5_monotransit.json`](findings/wave2_autoresearch/track5_monotransit.json) (`34` hits) · [`track6_ttv_anomalies.json`](findings/wave2_autoresearch/track6_ttv_anomalies.json) (`49` anomalies)

- **Multi-Track Cross-Hits (same star flagged in multiple tracks):**
  - **`TIC 456260074` (`TOI-6249.01`):** Solved at `49.6365 d` (`22×`) in Track 3B-Full **and** flagged in Track 5 (`EXOCOMET_SHARKFIN`, `SNR = 21.7`, `P(tgt) = 1.000`).
  - **`TIC 279741379` (`TOI-186.02` / HD 21749 b):** Track 6 TTV `dBIC = 605.6`, `RMS = 28.0 min` **and** Track 5 monotransit (`SNR = 25.0`, `3,728 ppm`).
  - **`TIC 428673146` (`TOI-6713.01`):** Track 6 TTV `dBIC = 167.7`, `RMS = 16.4 min` **and** Track 5 monotransit (`7.5h`, `659 ppm`, `SNR = 13.5`).
  - **`TIC 397362481` (`TOI-6276.01`):** Track 6 TTV `dBIC = 111.1`, `RMS = 20.2 min` **and** Track 5 monotransit (`2.5h`, `653 ppm`, `SNR = 12.7`).

| Track 5 Standout Cutouts | Track 6 Standout O−C TTV Diagrams |
| :---: | :---: |
| ![TIC 121490076 Exocomet Sharkfin](findings/wave2_autoresearch/figures/track5/TIC_121490076_EXOCOMET_SHARKFIN.png) | ![TOI-4399.01 O-C TTV](findings/wave2_autoresearch/figures/track6/TOI_4399.01_TIC_464646604_ttv.png) |
| ![TIC 301289516 Exocomet Sharkfin](findings/wave2_autoresearch/figures/track5/TIC_301289516_EXOCOMET_SHARKFIN.png) | ![TOI-802.01 O-C TTV](findings/wave2_autoresearch/figures/track6/TOI_802.01_TIC_167303382_ttv.png) |
| ![TIC 428673146 Monotransit](findings/wave2_autoresearch/figures/track5/TIC_428673146_MONOTRANSIT.png) | ![TOI-186.02 O-C TTV](findings/wave2_autoresearch/figures/track6/TOI_186.02_TIC_279741379_ttv.png) |

### 2D. Track 1 & Track 1B — Multimodal + Gaia-Neighbor Set Transformer Autoresearch

- **Wave-1 Track 1 (`280` trials, `220` TCEs):** OOF Top-5 Ensemble achieved `Brier = 0.0924`, `ROC-AUC = 0.9023` (full summary: [`findings/wave1_autoresearch/WAVE1_SUMMARY.md`](findings/wave1_autoresearch/WAVE1_SUMMARY.md)).
- **Wave-2 Track 1B (`150` trials, audit-clean zero holdout peeking, clean `CP/KP` vs `FP` labels + Gaia-Neighbor Set Transformer, [`track1b_experiments.jsonl`](findings/wave2_autoresearch/track1b_experiments.jsonl)):**
  - **Raw Analytic Baseline:** `Brier = 0.2037` (`AUC = 0.9102`)
  - **Temp-Scaled Analytic Baseline** (fit on train only, `T = 3.78, b = -0.65`): `Brier = 0.1620`
  - **OOF-Selected Top-5 Diverse Ensemble (Frozen Blind Holdout `N = 32`):** **`Brier = 0.1126`** (`-44.7%` vs raw analytic, **`-30.5%`** vs temp-scaled analytic), **`ROC-AUC = 0.8711`**.

![Wave-1 Track 1 Autoresearch Trajectory](findings/wave1_autoresearch/track1_autoresearch_trajectory.png)

---

## 3. Earlier Pilot 1 & Pilot 2 Baseline Findings

### 3A. Initial TESS Long-Period Planet Candidate Sample (`Zenodo 15466293`)

Full machine-readable table: [`findings/tess_candidates/survivors_table.csv`](findings/tess_candidates/survivors_table.csv) · ExoFOP calibration: [`findings/tess_candidates/exofop_calibration.json`](findings/tess_candidates/exofop_calibration.json)

| TIC ID | Coordinates (ICRS) | Tmag | Period (d) | Depth (ppm) | SNR | FPP | P(target) | Gaia RUWE | External Catalog Status |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **459928783** | `160.1149, +84.7880` | 10.84 | **11.067** | 1,113 | 7.4 | **0.0796** | 0.911 | 1.12 | **Unlisted candidate** (confirmed in 2019–2024 QLP above) |
| **138588540** | `176.3806, +65.5413` | 8.06 | **47.804** | 522 | 9.3 | **0.0647** | 1.000 | 0.99 | **Unlisted outer candidate** (`8:5` ratio to `TOI-1434.01`) |
| **167905035** | `151.7080, -29.9667` | 8.63 | **22.511** | 383 | 7.3 | **0.1870** | 1.000 | 1.18 | **Solves `TOI-4191.01`** (`33.000×` alias) |
| **63898957** | `15.2181, -24.4240` | 9.04 | **10.214** | 418 | 10.1 | **0.0430** | 1.000 | 1.25 | Blind recovery: `TOI-261` |
| **192415680** | `46.0610, +43.5577` | 9.21 | **91.172** | 2,330 | 32.1 | **0.0515** | 1.000 | 1.03 | Blind recovery: `TOI-6041 c` |

### 3B. Bright Northern Fading White Dwarf Survey & Track 4 / 4B Autoresearch

Full machine-readable summaries: [`findings/fading_white_dwarfs/survey_summary.json`](findings/fading_white_dwarfs/survey_summary.json) · [`findings/wave2_autoresearch/track4b_sawtooth_autoresearch.json`](findings/wave2_autoresearch/track4b_sawtooth_autoresearch.json)

| Metric | Live Archive Result |
| :--- | :--- |
| Standard-WD negative-control FPR | **`0 / 10` (`0.0%`)** |
| Published live-ZTF controls recovered (Track 4 / 4B) | **`5 / 7` (`71.4%` recall)** at **`100%` precision**, `F1 = 0.8333`, **`0.0%` CV/Contam FPR** |
| Surveyed bright northern Gaia DR3 WDs | `300` (`277` effective with `>= 50` ZTF epochs), `97.2%` peak completeness |
| **95% CL occurrence upper limit** | **`< 1.11%`** |

![Fading WD 300-star completeness heatmap](findings/fading_white_dwarfs/completeness_heatmap.png)

### 3C. Live Real-Sky 4-Axis Benchmark Results

Full metrics: [`findings/benchmarks/benchmark_summary.json`](findings/benchmarks/benchmark_summary.json)

| Axis 1 & 2 | Axis 3 & 4 |
| :---: | :---: |
| ![Axis 1 PSF comparison](findings/benchmarks/axis1_psf_comparison.png) | ![Axis 3 Multimodal ROC and Brier](findings/benchmarks/axis3_multimodal_roc_brier.png) |
| ![Axis 2 GP kernels](findings/benchmarks/axis2_gp_kernels.png) | ![Axis 4 Fading WD grid](findings/benchmarks/axis4_fading_wd_grid.png) |

---

## 4. Independent 41-Lens Deep Audit & Wave-3 Roadmap

An independent 41-lens methodological and statistical audit (`deep-audit-lenses`) was run across all pilots and autoresearch tracks, identifying 16 concrete issues (`AUD-01`–`AUD-16`, including holdout-selection leakage, exact binomial CIs on small holdouts, and cross-planet beat-alias checks — several already fixed in Wave 2) plus next-generation astrophysical methods:

- **Full 41-Lens Deep Audit Report:** [`findings/audit_and_roadmap/deep_audit_lenses_report.md`](findings/audit_and_roadmap/deep_audit_lenses_report.md)
- **Wave-3 Methods Roadmap** (*Multi-Roll Sky-Frame Joint TESS PSF Tomography* & *CLEAN-BLS Multi-Planet Peeling + Exact Missing-Transit Combinatorial Alias Solver*): [`findings/audit_and_roadmap/WAVE3_ROADMAP.md`](findings/audit_and_roadmap/WAVE3_ROADMAP.md)

---

## Follow-Up Priorities & Caveats

- All newly surfaced planet candidates (`TIC 191446688`, `TIC 292547242`, `TIC 459928783`, `TIC 138588540`), solved period aliases, monotransits, and TTV anomalies are **statistical candidates**, not confirmed planets; radial-velocity measurements, high-resolution speckle imaging, and sector-edge/momentum-dump cutout vetting (especially for Track 5 `15h` dips) are required for confirmation.
- All public sky data originate from NASA MAST (TESS SPOC & QLP), ExoFOP-TESS, NASA Exoplanet Archive, ESA/IRSA Gaia DR3, ZTF (via SNAD), NEOWISE-R, and SIMBAD.

## License

MIT — see [LICENSE](LICENSE).
