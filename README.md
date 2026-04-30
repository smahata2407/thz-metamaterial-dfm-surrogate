# Manufacturing-Aware Surrogate Modelling of a THz Metamaterial Absorber

This repository contains a proof‑of‑concept pipeline that replaces expensive FDTD simulations with an XGBoost surrogate model. It performs:

- Data ingestion and resonance‑peak extraction from a Kaggle THz metamaterial dataset
- Multi‑output regression (resonance frequency & peak absorption) from geometric parameters `a` and `hs`
- Monte Carlo yield analysis under ±15 nm fabrication noise

**Key Result:** The pipeline architecture is validated, but the yield prediction is currently over‑optimistic due to the tiny dataset (25 unique geometries). Phase 4 discusses this limitation and proposes future work.

**Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn, scikit‑learn, XGBoost.

**Author:** [Sayandeep Mahata](https://github.com/yourusername) – M.Sc. in Advanced Semiconductor Nanotechnologies.
