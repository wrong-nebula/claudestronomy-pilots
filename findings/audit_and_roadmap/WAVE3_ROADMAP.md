# Claudestronomy Wave-3 Research & Architecture Roadmap

Saved discovery methods & core upgrades queued for Wave 3 (building directly on the `wrong-nebula/deep-audit-lenses` 41-lens audit and Wave-2 GPU results).

---

## Method 1: Multi-Roll Sky-Frame Joint TESS PSF Tomography

### Motivation
Single-sector TESS TPFs (`21"/px`) suffer from camera coma, asymmetric optical PSF wings, and `< 1 px` degeneracy between a target star and close background eclipsing binaries (NEBs) — which caused Track 2's linear 3D de-blending to leak NEB flux (`NEB P(tgt) = 0.47` vs `0.27` static). Across TESS Cycles 1–7 (`S1–S90`), however, the spacecraft roll angle rotates by **`ΔPA = 27°–180°`** between sectors: camera PSF coma & pixel-phase systematics rotate with the detector, while the true eclipsing source remains fixed at `(RA, Dec)` on the sky.

### Mathematical Formulation
For every transit-bearing sector $s \in \{1, \dots, S\}$ with WCS matrix $\mathbf{W}_s = \texttt{tpf.wcs\_cd}$ and rotated empirical PSF $\text{PSF}_s(\mathbf{x}; \boldsymbol{\theta}_s)$:
1. Project every Gaia DR3 star $k$ (proper-motion propagated to sector $s$ epoch $t_s$) onto detector pixels $(c_{k,s}, r_{k,s}) = \mathbf{W}_s^{-1}(\alpha_k, \delta_k)$.
2. Evaluate the **joint sky-frame log-likelihood** across all rotated sectors simultaneously under per-star hypothesis $H_j$ (*"transit originates on star $j$, $0 \le \delta_j \le 1$"*) PLUS an `UNLISTED_BACKGROUND` free-sky-position hypothesis $H_{\text{bg}}(\alpha, \delta)$:
   $$\log \mathcal{L}(H_j) = \sum_{s=1}^{S} \log \mathcal{L}_s\!\left(\Delta \mathbf{F}_s \;\middle|\; \delta_j A_{j,s}\,\text{PSF}_s(c_{j,s}, r_{j,s})\right)$$
   with exact per-pixel inverse-variance weighting from local out-of-transit cadences (`|dt| in [0.85, 3.5] * T14`) and shared depth constraint $\delta_j$ across sectors.
3. Combine with Gaia `G`-to-`T` band brightness feasibility (`ΔT_max`) and compute Bayes factor $P(H_{\text{target}} \mid \{\Delta \mathbf{F}_s\}_{s=1}^S)$.

### Implementation Hooks
- Upgrade `exominer_vetting/fetch.py:fetch_tess_lightcurve_and_tpf()` to return **up to 6 distinct transit-bearing TPFs spanning maximum roll-angle diversity** (instead of `tpf_search[0]` only).
- Implement `localize_transit_multiroll_tomography(tpfs, period_days, epoch_btjd, t14_days, gaia)` in `exominer_vetting/prf_localize.py`.
- Benchmark head-to-head against static Empirical PSF (`AUC = 0.7438`) and Track 2B single-sector Nonlinear 3D TPF on a multi-sector ExoFOP holdout (`N >= 60`).

---

## Method 2: CLEAN-BLS Multi-Planet Peeling + Exact "Missing-Transit" Combinatorial Alias Solver on Combined SPOC + FFI (`S1–S90`)

### Motivation
Two empirical findings from Wave 1 & Wave 2:
1. Standard multi-planet SPOC searches generate **high-order harmonics** (`TIC 341630071` = `7×` `TOI-2147 b`) and **cross-planet beat aliases** (`TIC 306996324` = `TOI-776 c` + `TOI-776 b` beat at `21.241 d`).
2. Pulling newer **2022–2026 QLP/TESS-SPOC FFI sectors (`S40–S90`)** instantly turned 1-to-3-sector candidates into 5-to-7-year `SNR = 11–28` confirmations (`TIC 191446688`, `TIC 292547242`, `TIC 459928783`, `TOI-4361.01`).

### Algorithm
1. **Unified SPOC + FFI (`S1–S90`) Stitching:** Stitch all available `SPOC` 2-min + `TESS-SPOC` + `QLP` FFI sectors per target with per-sector cadence-weighted normalization and local 1.5-day running-median / SHO-GP detrending.
2. **Iterative CLEAN-BLS Multi-Planet Peeling:**
   - Start by masking **all known confirmed planets, TOIs, and CTOIs** on the target star (`±1.6 × T14`).
   - Run batched GPU BLS; whenever a significant signal passes (`SNR >= 7.5`), fit and peel its exact Keplerian transit model from the light curve, record its `(P_m, T0_m, T14_m)`, and iterate up to `M = 4` planets per star.
3. **Exact Combinatorial Duotransit / Alias Solver:**
   - For any pair of detected transits separated by $\Delta T = t_2 - t_1$, enumerate every physically admissible integer divisor $P_k = \Delta T / k$ ($k = 1, \dots, k_{\max}$ where $P_k \ge P_{\min}$).
   - Score every $P_k$ jointly with:
     - **Observed-epoch SNR sum** across all sectors `S1–S90`
     - **Explicit Missing-Transit Penalty:** exact log-likelihood penalty for every predicted epoch $t_0 + n P_k$ that falls inside clean observed TESS data with zero flux drop (eliminating false short sub-harmonics!)
     - **Winn Stellar-Density Duration Consistency:** $\mathcal{L}\!\left(T_{14,\text{obs}} \;\middle|\; P_k, \rho_\star\right)$ (disfavoring periods whose circular transit duration strongly violates the Gaia/TIC stellar density)
     - **Leave-One-Transit-Out (LOTO) invariance** & `k = 1..35` cross-planet harmonic/beat exclusion.

### Implementation Hooks
- Build unified MAST `SPOC` + `QLP` + `TESS-SPOC` fetcher (reusing our fast pure-Python FITS BINTABLE parser for QLP FFIs).
- Run across all bright multi-planet TOIs (hunting hidden outer siblings like `TOI-1434` / `TIC 138588540`) and all remaining ExoFOP duotransit / single-transit `PC`s.

---

## Core Package P0 Hygiene Checklist (To Fold Into Wave 3)
From `deep_audit_lenses_report.md`:
- [ ] **`AUD-02`:** Bundle local `nasa_pscomppars.csv` snapshot & fail closed (`UNVERIFIED_CATALOG_OUTAGE`) when NASA TAP returns HTTP 403.
- [ ] **`AUD-03`:** Never cache failed HTTP/TAP lookups (`status=0` / `{"match": False}` / `{"is_eb": False}`) as permanent negative results; scrub poisoned caches.
- [ ] **`AUD-05`:** Thread-local `requests.Session`, lock-protected `RateLimiter`, atomic JSON/NPZ writes, and one-time SQLite WAL initialization.
- [ ] **`AUD-06`:** Remove double-counted penalty terms & `d_chi2 < 16` density snap-back in `physics_transit.py` / `bayesian_fpp.py`; require `gaia` + `prf` tested for `PASS_CANDIDATE`.
- [ ] **`AUD-11`:** Fetch IRSA ZTF metadata (`seeing`, `airmass`, `magzp`) on triggered SNAD WD candidates so `check_ztf_systematics_veto` is live, and align `gpu_surrogates.py` null channels with `detect.py`.
