# Federated Explainable Agentic Intelligence (FEAI) for Smart City Decision Support

Public research-code repository accompanying **“Federated Explainable Agentic Intelligence for Decentralized and Trustworthy Sustainable Smart City Decision Support.”**

This repository provides an executable Python experiment for the **UCI Smart Grid Stability domain**, plus manuscript-reported tables transcribed from the paper for reference. It does **not** claim to reproduce the paper's four-domain results from this single-domain script.

## Repository contents

- `src/FEAI_Code.py` — runnable experiment: centralized model, FedAvg, post-hoc explainability (SHAP), agentic-style client selection, and FEAI variant; evaluation, plots, and artifacts.
- `results/manuscript_reported_*.csv` — results transcribed from the manuscript (Tables 8, 9, 13, and 14); these are manuscript-reported values, not independently reproduced by running this script.
- `results/MANUSCRIPT_RESULTS_SOURCE.txt` — provenance and distinction between paper values and execution results.
- `results/figures/` — visualizations from manuscript-reported values.
- `requirements.txt` — packages needed to run the code.
- `data/README.md` — dataset notes.

## Run in Google Colab

1. Clone the repository:
   ```python
   !git clone https://github.com/<YOUR-GITHUB-USERNAME>/<YOUR-REPOSITORY>.git
   %cd <YOUR-REPOSITORY>
   ```
2. Install dependencies:
   ```python
   %pip install -r requirements.txt
   ```
3. Run:
   ```python
   !python src/FEAI_Code.py
   ```

The code searches for `Data_for_UCI_named.csv` locally and downloads the UCI archive if it is not found. If automatic retrieval fails, place the CSV in the working directory or `/content` and rerun.

## Run locally

Python 3.10+ recommended.

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python src/FEAI_Code.py
```

## Dataset and experiment scope

The executable script currently evaluates UCI Electrical Grid Stability data. It does not reproduce METR-LA, Air Quality, or Chicago Crime experiments. The code's experimental results are generated at execution time and saved in `/content/FEAI_review_results` (as configured in the script).

## Results integrity

- Manuscript tables are stored separately from runtime experiment outputs and are explicitly labeled as manuscript-reported.
- Running the code does not guarantee the manuscript's reported metrics.
- Report actual runtime outputs as experimental results only after execution and validation.
- This implementation is a research prototype. It is not a production smart-city control system.

## Manuscript-reported result tables

The `results/` directory includes CSV transcription of Table 8 (comparative predictive and decision performance), Table 9 (domain-wise performance), Table 13 (ablation analysis), and Table 14 (comparative differences), with source notes.

## Citation

If you use this code, cite the accompanying manuscript and acknowledge this repository. Add the publication DOI and repository DOI (if created) here when available.
