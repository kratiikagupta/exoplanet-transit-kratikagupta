# Finding Exoplanets in Kepler Data

**Exoplanet Transit Detection and Injection-Recovery with Kepler/TESS**

Kratika Gupta · Perihelion Winter Project (Equinox IITG × APC IITP) · Exoplanet Sciences

**Status:** Week 1 done (Checkpoint 1). Weeks 2 to 4 in progress.

---

## What this project does

When a planet passes in front of its star, the star dims a little. This project builds a Python pipeline that:

1. downloads real Kepler/TESS light curves from NASA's MAST archive,
2. removes stellar and spacecraft trends,
3. searches for repeating dips with Box Least Squares (BLS),
4. fits a transit model to measure the planet's radius,
5. injects fake planets to measure how many planets the pipeline would miss (completeness).

Built from the club template: <https://github.com/Nightwings24/exoplanet-transit-winter-project>

---

## My target: Kepler-6

| | |
|---|---|
| **Star** | Kepler-6 (KIC 10874614) |
| **Planet** | Kepler-6 b, a hot Jupiter |
| **Data** | Kepler long cadence (30 min), PDCSAP flux |
| **Data used so far** | First 4 of 15 available quarters |

**Why Kepler-6?** Its planet transits about every 3.2 days and blocks around 1% of the starlight. That is large enough to see by eye, so it is a clear test case for every step of the pipeline.

---

## Figure: Kepler-6 light curve

![Kepler-6 light curve, SAP (top) and PDCSAP (bottom)](figures/target_lightcurve.png)

- **Top (SAP):** raw flux. It drifts and jumps because of spacecraft pointing and temperature changes.
- **Bottom (PDCSAP):** corrected flux. It is flat near 1.0, so the repeated transit dips are clearly visible.
- The short first segment (Quarter 0) still has a leftover wiggle in PDCSAP. I will handle it when detrending in Week 2.
- The gaps fall between quarters, when the spacecraft rotated and sent data to Earth.

---

## Star and planet values

I use the TEPCat catalogue (Southworth) for Kepler-6, because it lists uncertainties. Other sources give different numbers, which I note below.

| Quantity | Value | Source |
|---|---|---|
| Stellar radius | 1.261 (+0.061, −0.028) R☉ | TEPCat |
| Stellar mass | 1.114 (+0.158, −0.073) M☉ | TEPCat |
| Orbital period | 3.23469940 ± 0.00000035 d | TEPCat |
| Planet radius | 1.169 (+0.056, −0.026) R_Jup (about 13.1 R⊕) | TEPCat |
| Transit depth | about 1.3% | TEPCat |

**Other published values (for the discussion in my report):**

| Source | Stellar radius | Stellar mass | Planet radius |
|---|---|---|---|
| Wikipedia (discovery values) | 1.391 R☉ | 1.209 M☉ | 1.323 ± 0.026 R_Jup |
| NASA Exoplanet Archive overview | 1.08 to 1.26 R☉ | n/a | 1.304 R_Jup |

Looked up on 16 December 2026. The stellar radius differs by more than 10% between sources. Since the planet radius I measure scales with the stellar radius, this will affect my Week 3 comparison.

---

## Is the planet detectable? (expected SNR)

I estimated the signal-to-noise ratio before searching:

> SNR ≈ (depth ÷ noise) × √(number of in-transit points)

A planet is detectable if the SNR is 7 or more.

| | Kepler-10 b (reference) | **Kepler-6 b (my target)** |
|---|---|---|
| Expected depth | 160 ppm | 9071 ppm |
| Transit duration | 1.9 h | 3.3 h |
| Number of transits | about 135 | about 71 |
| In-transit points | about 517 | about 471 |
| Noise per point | n/a | 135 ppm |
| **Expected SNR** | **about 25** | **about 1456** |

**Result:** Kepler-6 b should be very easy to detect (SNR far above 7), so it is a good target. Kepler-10 b, the small planet I will recover first in Week 2, is harder but still comfortably detectable.

*Notes:* the expected depth is the simple estimate (Rp/R★)². The real dips are a bit deeper because of stellar limb darkening. Kepler-10 values: R★ = 1.065 R☉, M★ = 0.910 M☉ (Fogtmann-Schulz et al. 2014), P = 0.8374907 d, Rp = 1.47 R⊕.

---

## How to reproduce

In Google Colab, run this in the first cell:

```bash
!git clone https://github.com/kratiikagupta/exoplanet-transit-kratikagupta.git
%cd exoplanet-transit-kratikagupta
!pip install -q lightkurve astropy numpy scipy matplotlib wotan batman-package emcee tqdm
```

Then open `notebooks/01_download_and_plot.ipynb` and run the cells from top to bottom. To recreate the figure and the SNR table, use `MY_TARGET = "Kepler-6"` in Section 7. Data is downloaded from MAST at run time, so no data files are stored here.

> Colab resets after a period of inactivity. If cells start failing with "name not defined" or "No module named", rerun the setup cell first.

---

## Repository layout

```
notebooks/   one notebook per week (00 to 04)
src/         transitpipe package (download, detrend, search, fit, inject)
scripts/     command-line versions of the pipeline
figures/     saved plots
tests/       offline tests
LOG.md       weekly progress notes
```

---

## Progress

| Week | Goal | Status |
|---|---|---|
| 1 | Set up, download and plot a real light curve, choose a target | ✅ Done |
| 2 | Detrend, run BLS, recover Kepler-10 b | ⬜ Not started |
| 3 | Fit a transit model, measure the planet radius | ⬜ Not started |
| 4 | Injection-recovery, completeness map, final report | ⬜ Not started |

Details are in `LOG.md`.

---

## Credits

- Data from the Kepler and TESS missions, obtained from the Mikulski Archive for Space Telescopes (MAST) at the Space Telescope Science Institute.
- Software: Lightkurve, Astropy, NumPy, SciPy, Matplotlib, batman, wotan.
- Parameters: NASA Exoplanet Archive; TEPCat (<https://www.astro.keele.ac.uk/jkt/tepcat/>); Fogtmann-Schulz et al. (2014).
- Template: Nightwings24/exoplanet-transit-winter-project (MIT licence).
