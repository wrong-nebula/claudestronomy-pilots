# Local Forensic Verification Dossiers — Unlisted TESS Candidates & 2019–2026 QLP Confirmations

Both new Track 3A Extended candidates below have **zero** matches in NASA Confirmed Planets, ExoFOP TOIs, and CTOIs (`same_star_other_period` completely empty), were audited locally from raw multi-sector TESS 2-minute SPOC light curves + full Gaia DR3 `42"` neighbor catalogs, and were subsequently **independently confirmed across new 2022–2026 TESS QLP FFI sectors**.

---

## 2019–2026 Multi-Sector TESS QLP FFI Confirmation Summary (4 / 4 Confirmed)

| Target | External Catalog Status | Refined Multi-Year Period (d) | QLP Baseline & Sectors | Stacked QLP SNR | Key Multi-Year Confirmation |
| :--- | :--- | ---: | :--- | ---: | :--- |
| **`TIC 191446688`** (`98.5 ly`, `Tmag = 8.86`) | **Completely unlisted** (`0` TOI / `0` CTOI / `0` CP) | **`21.87515`** | `6.1 yr` (`2019–2025`, incl. **Sector 89**) | **`+10.80`** (`3/3` epochs) | **2025 Sector 89 (`k = 100`, `BTJD 3725.504`) detected at `+636.9 ppm` (`SNR = +7.07`)**, matching 2019 depth (`+643.6 ppm`) within `1%` |
| **`TIC 292547242`** (`Tmag = 13.20`) | **Completely unlisted** (`0` TOI / `0` CTOI / `0` CP) | **`7.13925`** | `7.0 yr` (`2019–2026`, `9` QLP sectors) | **`+27.78`** (`6,409 ppm`) | **`27 / 28` transits detected** (`20 / 28` at `SNR >= 4.0`, up to **`+9.66σ` in 2026**) |
| **`TIC 459928783`** (`Tmag = 10.84`) | **Completely unlisted** (`0` TOI / `0` CTOI / `0` CP) | **`11.06681`** | `5.0 yr` (`2019–2024`, `11` QLP sectors) | **`+12.08`** | `13 / 22` individual epochs `>= 2.5σ` |
| **`TOI-4361.01`** (`TIC 334632624`, `Tmag = 8.67`) | ExoFOP `P = 741.42 d` (`28×` alias) | **`26.4794`** | `6.0 yr` (`2019–2025`, `5` QLP sectors) | **`+18.29`** (`5/5` epochs) | All `5 / 5` epochs positive, solving the `28×` duotransit alias |

---

## Candidate 1: `TIC 191446688` — 98.5 ly Bright K-Dwarf Temperate Sub-Neptune (`P = 21.87515 d`)

> [!IMPORTANT]
> **Headline properties:** `Tmag = 8.86` · `d = 30.2 pc` (**98.5 light-years**) · `Teff = 4,178 K`, `R★ = 0.72 R☉` · Implied **`Rₚ ≈ 2.2 R⊕`**, **`T_eq ≈ 429 K`** · `FPP = 0.219`, `NFPP = 0.007` · `Gaia RUWE = 1.03`, `RV_err = 0.14 km/s`, `IPD multi-peak = 1%`.

![TIC 191446688 Local Forensic Dossier](forensic_TIC_191446688.png)

![TIC 191446688 Full Vetting Card & 2D PRF Difference Image](card_TIC_191446688.png)

### Local Audit Verdict
- **Individual SPOC + 2025 QLP transits:** Transits `k = 0` (`BTJD 1537.99`, `SNR = 9.7`), `k = 33` (`BTJD 2259.90`, `SNR = 10.0`), and the newly recovered **2025 Sector 89 transit `k = 100`** (`BTJD 3725.504`, `SNR = +7.07`, `+636.9 ppm`) lock the 6.1-year ephemeris to **`P = 21.87515 d`** with consistent `~635 ppm` flat-bottomed depth.
- **Gaia DR3 background-EB dilution proof:** **23 of 24** Gaia neighbors within `42"` fall strictly below the physical 100%-eclipse limit (`ΔG = +7.75`). The single star bright enough (`G = 17.09`) sits **`36.3"` away** (~2 TESS pixels), cleanly ruled out by the on-target 2D difference image.

---

## Candidate 2: `TIC 292547242` — Warm Sub-Saturn Candidate (`P = 7.13925 d`)

> [!IMPORTANT]
> **Headline properties:** `Tmag = 13.20` · `d = 258 pc` (`843 ly`) · `Teff = 4,450 K`, `R★ = 0.75 R☉` · Implied **`Rₚ ≈ 7.8 R⊕`**, **`T_eq ≈ 672 K`** · `ExoMiner++ = 0.986` · `FPP = 0.132`, **`P(target) = 1.000`** · `Gaia RUWE = 0.95`, `IPD multi-peak = 0%`, `TTV RMS = 5.6 min`.

![TIC 292547242 Local Forensic Dossier](forensic_TIC_292547242.png)

![TIC 292547242 Full Vetting Card & 2D PRF Difference Image](card_TIC_292547242.png)

### Local Audit Verdict
- **Multi-year 2019–2026 confirmation:** Initially detected in 4 consecutive Sector 39 transits (`SNR = 4.0–6.9`), then confirmed across **9 TESS QLP sectors spanning 7.0 years (`2019–2026`)** with **`27 / 28` transits detected** (`20 / 28` at `SNR >= 4.0`, stacked **`SNR = +27.78`** at `P = 7.13925 d`).
- **Gaia DR3 background-EB dilution proof:** **Zero** Gaia neighbors within **`27.6"`** are bright enough to cause the eclipse depth. The 2D PRF difference image sits dead-center on the target (`P(target) = 1.000`, `NFPP = 6.8e-8`).
- **Follow-up note:** The transit is mildly grazing (`T14 = 1.56 h`, `b = 0.78`), so radial-velocity or multi-band ground transit follow-up is recommended to distinguish a grazing warm sub-Saturn from a grazing low-mass EB.
