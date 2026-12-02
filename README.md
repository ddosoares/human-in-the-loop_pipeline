# human-in-the-loop_pipeline
Closed-loop Active Learning and Human-in-the-Loop (HITL) 2D U-Net pipeline for Cerrado land-cover mapping using Sentinel-2, MapBiomas, and Google Earth Engine. Evaluates bidirectional spatial/phenological domain adaptation (Cristalina–Querência) and geostatistical error continuity via Ordinary Kriging.


# Bidirectional Domain Adaptation & Uncertainty-Guided HITL Deep Learning for Cerrado Land-Cover Mapping

Official PyTorch and Google Earth Engine (GEE) implementation of the closed-loop **Human-in-the-Loop (HITL) Active Learning** framework for semantic segmentation across contrasting agricultural frontiers in the Brazilian Cerrado biome (**Cristalina, GO** and **Querência, MT**).

## Overview
Continental-scale land-use and land-cover (LULC) reference maps (e.g., MapBiomas) contain systemic label noise in heterogeneous tropical savannas, causing deep convolutional networks to suffer from majority-class mode collapse and severe spatial/phenological dataset shift. 

This pipeline couples a **2D U-Net** (trained with per-band Z-score standardization and inverse-prevalence class-weighted cross-entropy loss) with **predictive Shannon entropy querying** to isolate high-uncertainty Sentinel-2 patches (`64 × 64` pixels, 10 m) for targeted expert photointerpretation using submetric Google Earth imagery, followed by bidirectional domain transfer and geostatistical error modeling.

## Pipeline Workflow
1. **Multi-Spectral Data Acquisition (GEE):** Extracts cloud-masked Dry and Wet season median composites from Sentinel-2 MSI Level-2A (6 reflective bands + NDVI and EVI) paired with MapBiomas Collection 8.0 pseudo-labels.
2. **Automated Baseline (Phase A):** Evaluates standard 2D U-Net semantic segmentation under uncalibrated continental reference labels.
3. **Uncertainty-Guided Active Querying:** Ranks candidate spatial tiles via mean predictive Shannon entropy and exports synchronized KML dossiers for blind expert visual auditing.
4. **Closed-Loop HITL Retraining & Bidirectional Transfer (Phase B):** Integrates expert-verified ground truth to evaluate:
   - *Source Intra-Domain* (Cristalina $\rightarrow$ Cristalina)
   - *Forward Spatial Transfer* (Cristalina $\rightarrow$ Querência)
   - *Reverse Frontier Adaptation* (Querência $\rightarrow$ Cristalina)
5. **Diagnostic & Geostatistical Evaluation:** Computes Overall Accuracy (OA), Cohen's Kappa, unweighted Macro F1, Pontius Quantity ($Q$) and Allocation ($A$) disagreements, probabilistic calibration (ECE, Brier Score), and 2D Ordinary Kriging surfaces (`GSTools`) of patch-level accuracy.

## Tech Stack
* **Deep Learning & Metrics:** Python 3.12, PyTorch 2.1, `scikit-learn`
* **Geospatial & Cloud EO:** Google Earth Engine API (`ee`), `geemap`, `rasterio`, `geopandas`
* **Geostatistics & Visualization:** `GSTools`, `matplotlib`, `seaborn`

## Citation
If you use this code or the audited KML sample footprints in your research, please cite:
> Soares, D. O., Bias, E. S., & Happ, P. (2026). *Bidirectional Domain Adaptation and Uncertainty-Guided Human-in-the-Loop Deep Learning for Cerrado Land-Cover Mapping*. Graduate Program in Applied Geosciences and Geodynamics, Universidade de Brasília (UnB).
