# Project Log

## Week 1 (7 to 13 Dec 2026)
- Created my repo from the club template and set up Google Colab.
- Downloaded and plotted Kepler-10 and Kepler-6 light curves with Lightkurve.
- Compared SAP and PDCSAP flux: SAP drifts with spacecraft effects, PDCSAP is flat and shows the transits.
- Calculated the expected SNR before searching. Kepler-10 b: about 25. Kepler-6 b: about 1456.
- Chose Kepler-6 as my target (deep 1% transit, 3.2 day period).
- Problem: Colab reset and cells failed with "name not defined" and "No module named transitpipe". Fixed by rerunning one setup cell that clones the repo and installs packages.
- Problem: notebook saved to the wrong folder on GitHub. Fixed by saving again with the path notebooks/01_download_and_plot.ipynb.
- Confusing: published stellar radius differs between sources (1.08 to 1.39 solar radii).
- Next: notebook 02, detrending and BLS to recover Kepler-10 b.
