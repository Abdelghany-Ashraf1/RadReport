# RadReport AI

An AI-assisted chest X-ray analysis, structured radiology report generation (`FINDINGS` / `IMPRESSION`), and Grad-CAM visual explainability system.

## Links & Resources
* **Kaggle Notebook:** [RadReport Kaggle](https://www.kaggle.com/code/aboudelbnhawy/radreport)
* **GitHub Repository:** [RadReport GitHub](https://github.com/Abdelghany-Ashraf1/RadReport)

## Core System Overview
* **Dataset & Preprocessing:** Built on Indiana University Chest X-ray (IU X-ray) records (`384×384` standardization, CLAHE multi-scale channels, and train/validation/test splitting).
* **Model Architecture:** Dual-view `DenseNet121` (`CheXNet`) encoders with Squeeze-and-Excitation (`SE`) attention, lateral masking/gated fusion, and a 3-layer Transformer decoder producing `FINDINGS`, `IMPRESSION`, and plain-language patient summaries.
* **Post-Processing & Guardrails:** Dual-threshold calibration (`optimal_thresholds.json` and `screen_thresholds.json`), repetition and n-gram controls, clinical memory retrieval fallback, rule-based consistency checks, watchlist alerts, and `58%/42%` Grad-CAM overlays[cite: 4, 5, 6, 13, 17].

> **Decision Support Notice:** This AI system is intended solely to assist healthcare professionals and is not a certified medical diagnosis[cite: 4, 13].
