# Claudestronomy Pilots — Live Sky Findings

Observational findings and real-sky benchmark results from two archival astrophysics searches over public NASA TESS, Gaia DR3, ZTF, and NEOWISE data.

> **Repository scope:** This repository publishes **verified observational findings, diagnostic figures, and real-sky benchmark results only**. All candidate metrics were cross-checked against ExoFOP-TESS (TOIs & CTOIs), NASA Exoplanet Archive (`pscomppars`), Gaia DR3, and SIMBAD.

---

## Summary of Headline Findings

1. **Three unlisted / period-resolved TESS long-period planet candidates (`P = 11.1–47.8 d`, `FPP = 0.065–0.187`, `RUWE = 0.99–1.18`)** recovered from unvetted multi-sector ExoMiner++ TCEs (`Zenodo 10.5281/zenodo.15466293`), alongside blind recoveries of published confirmed planets **`TOI-6041 c`** (`P = 91.2 d`, 2025) and **`TOI-261`** (`P = 10.2 d`).
2. **Calibrated `< 1.11%` (95% CL) occurrence upper limit on deep long-duration fading white dwarfs** across **300 bright northern Gaia DR3 white dwarfs** (`277` effective WDs with `>= 50` ZTF epochs, `97.2%` peak completeness, `0/10` false positives on spectrophotometric standards, and live ZTF recoveries of `ZTF J0139+5245`, `WD 1145+017`, `ZTF J0328-1219`, and `WD 1054-226`).
3. **4-Axis live real-sky benchmark results** on frozen ExoFOP-TESS (`N = 24`) and Fading WD (`N = 18`) holdouts demonstrating **`ROC-AUC = 0.900–1.000`**, **`0.0%` false-positive rate** on photometric/Gaia-rejectable FPs and standard WDs, and an **18% relative Brier score reduction** (`0.1825 → 0.1498`) from a calibrated multimodal hybrid posterior.

---

## 1. TESS Long-Period Planet Candidate Findings

From a 150-target sample of high-score unvetted non-TOI TCEs in `Zenodo 15466293` (`150/150` Gaia DR3 resolved; `43/150` rejected upfront by Gaia astrometry/crowding), multi-sector vetting yielded **5 visually verified clean survivors** (`P = 10.2–91.2 d`, all `NFPP <= 0.0002`, `P(target) >= 0.91`, `RUWE <= 1.25`).

Full machine-readable table: [`findings/tess_candidates/survivors_table.csv`](findings/tess_candidates/survivors_table.csv)

| TIC ID | Coordinates (ICRS) | Tmag | Period (d) | Depth (ppm) | SNR | Transits | FPP | NFPP | P(target) | Δlog₁₀ρ★ | Gaia RUWE | Neighbors (42") | External Catalog Status |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **459928783** | `160.1149, +84.7880` | 10.84 | **11.067** | 1113 | 7.4 | 8 | **0.0796** | 0.0002 | 0.911 | +0.42 | 1.12 | 4 | **New unlisted candidate** (`0` TOIs, `0` CTOIs, `0` confirmed) |
| **138588540** | `176.3806, +65.5413` | 8.06 | **47.804** | 522 | 9.3 | 3 | **0.0647** | 0.0000 | 1.000 | +0.09 | 0.99 | 0 | **New unlisted outer candidate** (`1.60×` period ratio to `TOI-1434.01` `P=29.87 d`, which flags unexplained TTVs on ExoFOP) |
| **167905035** | `151.7080, -29.9667` | 8.63 | **22.511** | 383 | 7.3 | 3 | **0.1870** | 0.0000 | 1.000 | +0.01 | 1.18 | 3 | **Period resolution for `TOI-4191.01`** (ExoFOP lists `P=742.86 d = 33.000 × 22.511 d`, noted *"actual period is likely shorter"*) |
| **63898957** | `15.2181, -24.4240` | 9.04 | **10.214** | 418 | 10.1 | 6 | **0.0430** | 0.0000 | 1.000 | -0.14 | 1.25 | 0 | **Blind recovery:** `TOI-261` confirmed multi-planet host |
| **192415680** | `46.0610, +43.5577` | 9.21 | **91.172** | 2330 | 32.1 | 3 | **0.0515** | 0.0000 | 1.000 | +0.12 | 1.03 | 10 | **Blind recovery:** `TOI-6041 c` (confirmed 2025, `P ~ 88 d`) |

### Diagnostic Cards — Three Unlisted / Period-Resolved Candidates

#### `TIC 459928783` (`P = 11.067 d`, `1113 ppm`, `FPP = 0.080` — Completely Unlisted)
![TIC 459928783 diagnostic card](findings/tess_candidates/TIC_459928783.png)

#### `TIC 138588540` (`P = 47.804 d`, `522 ppm`, `FPP = 0.065` — Unlisted Outer Candidate in `TOI-1434`)
![TIC 138588540 diagnostic card](findings/tess_candidates/TIC_138588540.png)

#### `TIC 167905035` (`P = 22.511 d`, `383 ppm`, `FPP = 0.187` — Solves True Period of `TOI-4191.01`)
![TIC 167905035 diagnostic card](findings/tess_candidates/TIC_167905035.png)

### Live ExoFOP-TESS Blind Calibration

On a live ExoFOP-TESS blind holdout (`6 CP` vs `5 FP` across `NEB`, `EB`, `BEB`, `SB_RV_ONLY`, and `FP_OTHER`; full breakdown in [`findings/tess_candidates/exofop_calibration.json`](findings/tess_candidates/exofop_calibration.json)):

- **ROC-AUC:** **`1.0000`** | **Brier Score:** **`0.0134`**
- **False-Positive Rate:** **`0/5` (`0.0%`)** (median FP `FPP = 1.000`; `TOI-151.01` NEB caught at `NFPP = 0.9965`; `TOI-156.01` RV binary caught via `8.2×` Gaia RV error inflation)
- **Confirmed-Planet Recovery:** **`5/6` (`83.3%`)** (median CP `FPP = 0.058`; clean recovery of `Pi Men c`, `L 98-59`, `TOI-270`, `TOI-700`, `TOI-118`, with `TOI-125.01` flagged for its known close neighbor at `NFPP = 0.181`)

---

## 2. Bright Northern Fading White Dwarf Survey Findings

Survey of **300 unique bright northern Gaia DR3 white dwarfs** (`14.0 <= G <= 17.5`, `Dec > -25°`, `277` effective WDs with `>= 50` ZTF epochs), calibrated against 10 spectrophotometric standard WDs and published transiting-debris / fading WDs.

Full machine-readable summary: [`findings/fading_white_dwarfs/survey_summary.json`](findings/fading_white_dwarfs/survey_summary.json)

| Metric | Live Archive Result |
| :--- | :--- |
| Standard-WD negative-control FPR | **`0 / 10` (`0.0%`)** |
| Published live-ZTF controls detected | `ZTF J0139+5245` (`28.5%` drop, `30.7σ`, `q=0.0035`), `WD 1145+017` (`31.3%` drop, `18.9σ`, `q=0.0035`), `ZTF J0328-1219` (`17.9σ`, `q=0.0035`), `WD 1054-226` (`5.0σ`, `q=0.0168`) |
| Surveyed bright northern Gaia DR3 WDs | `300` (`277` effective with `>= 50` ZTF epochs) |
| Surviving new candidates after audit | **`0`** (`1` flagged target `WDJ012942.79+422817.4` rejected as a `4.9"` double-OID neighbor blend) |
| Peak optical completeness | **`97.2%`** (`95%` flux drop, `365 d` duration) |
| **95% CL occurrence upper limit** | **`< 1.11%`** |

### Completeness & Live Control Recovery

![Fading WD 300-star completeness heatmap](findings/fading_white_dwarfs/completeness_heatmap.png)

![ZTF J0139+5245 live ZTF positive control](findings/fading_white_dwarfs/ZTF_J0139_5245_control.png)

---

## 3. Live Real-Sky 4-Axis Benchmark Results

Evaluated strictly out-of-sample on frozen real-sky holdout packs (`ExoFOP-TESS N = 24` with multi-sector SPOC data + TPFs + Gaia DR3; `Fading WD N = 18` with published positives + CV/variable contaminants + standard WDs; full metrics in [`findings/benchmarks/benchmark_summary.json`](findings/benchmarks/benchmark_summary.json)).

| Benchmark Axis | Winner / Best Result | Key Live Real-Sky Metrics |
| :--- | :--- | :--- |
| **Axis 1 — Pixel Localization PSF** | Circular Gaussian PRF / Empirical TPF PSF (tie on AUC) | `ROC-AUC = 0.9000`, `Mean NEB P(tgt) = 0.0000`, `Mean NEB NFPP = 1.0000`, `0.0%` phot+Gaia FPR (`N = 20` TPFs) |
| **Axis 2 — Multi-Sector Red-Noise Modeling** | **Per-Sector SHO** (Brier) / **Per-Sector Student-t** (AUC & Pi Men c) | `5-Fold CV Brier = 0.1637` (vs `0.1804` global), `CV ROC-AUC = 0.9097` (Student-t), `Pi Men c FPP = 0.0652–0.0755` (vs `0.1663` global), `0.0%` phot+Gaia FPR |
| **Axis 3 — Multimodal vs Analytic Calibration** | **Log-Odds Calibrated Hybrid** | **`Brier = 0.1498`** (vs `0.1825` analytic & `0.1666` neural), **`ECE = 0.1246`** (vs `0.2194` analytic), **`Log-Loss = 0.4862`**, **`CP TPR = 83.3%`** |
| **Axis 4 — Fading WD Sensitivity Grid (81 configs)** | `fast_debris \| llr=8 \| dipN=3 \| dustBF=2` | **`100.0%` Precision**, **`0.0%` Standard-WD FPR**, **`0.0%` CV/Contaminant FPR**, `F1 = 0.600` on real ZTF+NEOWISE |

| Axis 1 & 2 | Axis 3 & 4 |
| :---: | :---: |
| ![Axis 1 PSF comparison](findings/benchmarks/axis1_psf_comparison.png) | ![Axis 3 Multimodal ROC and Brier](findings/benchmarks/axis3_multimodal_roc_brier.png) |
| ![Axis 2 GP kernels](findings/benchmarks/axis2_gp_kernels.png) | ![Axis 4 Fading WD grid](findings/benchmarks/axis4_fading_wd_grid.png) |

---

## Follow-Up Priorities & Caveats

- **`TIC 459928783`, `TIC 138588540`, `TIC 167905035`** are statistical planet candidates (`FPP = 0.065–0.187`), not confirmed planets; radial-velocity / high-resolution speckle follow-up and full-sector TTV/ephemeris analysis are required for confirmation.
- All public sky data originate from NASA MAST (TESS SPOC), ExoFOP-TESS, NASA Exoplanet Archive, ESA/IRSA Gaia DR3, ZTF (via SNAD), NEOWISE-R, and SIMBAD.

## License

MIT — see [LICENSE](LICENSE).
