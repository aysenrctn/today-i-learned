# 🤖 Artificial Intelligence: Reproducible XGBoost Runs, 2020 Sensitivity Analysis & Final Results Write-Up

Today, I finalized the forecasting & ablation section of our migration-network (SNA) report with the latest tuned results, made the XGBoost runs bit-for-bit reproducible, ran a missing sensitivity experiment, and reviewed/merged the team's data, anomaly-detection, pipeline and slide PRs.

### 🚀 Key Technical Deliverables
* **Deterministic XGBoost Training:** Discovered that `tree_method="hist"` gives different trees on machines with different core counts, even with a fixed seed, because gradients are summed in parallel and the floating-point summation order changes. Replaced `n_jobs=-1` with a fixed `XGB_THREADS = 16`, pinned `xgboost` in `requirements.txt`, and documented the exact library versions. Retraining M0/M1/M3/M4 then reproduced the stored predictions exactly (with 8 threads, M1 test RMSE drifts `0.3741 → 0.3744`). Random Forest does not depend on `n_jobs`, so it keeps all cores.
* **Results Section from Real Data:** Replaced the placeholder table and the "interpretation checklist" with the tuned results: a full ablation table (RMSE / MAE / R² on log scale, CPC, Spearman ρ, MAE on the largest 5% of flows, total ratio) and a per-year test-error table.
* **Findings Written Up:**
  * Network features lower the gravity model's test RMSE by ~11% (`0.421 → 0.374`) *without* any past flow, and M1 is the only no-lag family that beats the naive baseline.
  * Once the lagged flow is available it dominates: past-flow features take ~78% of SHAP importance in M3, so the network's extra gain shrinks.
  * The earthquake year carries over into 2024 through *t*−1 inputs: lag-based models overestimate totals (1.28–1.50× of observed), while the gravity model's error stays flat across years.
  * Dropping the `in_backbone` feature barely changes M1 (`0.374 → 0.383`), so the network gain is not just a hidden past-flow effect.
* **2020 Sensitivity Run:** The `--include-2020` option existed in the README but its output folder was missing, so I ran it on real data. All test RMSEs moved by ≤ 0.02 and the main conclusions held, but one result (M3 vs. M2 with XGBoost) turned out to be design-dependent, which I stated explicitly. Excluding 2020 stays as the main setting.
* **Quantified Limitations:** Added the anomaly-flagged training year and a hand-built adjacency list with two known errors (4 of 6,480 ordered pairs). After a teammate re-ran the models with the corrected list, I aligned my section with the measured impact (RMSE ≤ 0.0024, excess-outflow estimate ≈ +3%) and kept the wording consistent with the data-preparation section.
* **Reference Cleanup:** Fixed an incomplete citation using its DOI record.
* **PR Reviews & Merges:** Reviewed and merged the community-feature update, Isolation Forest anomaly analysis, data-preparation section draft, a single-command `run_all.py` pipeline with its test, and presentation slides.

### 💡 Insight
"Same seed" is not the same as "same result": parallel histogram-based boosting is sensitive to thread count and library version. When model families are separated by only ~0.01 RMSE, unpinned threads can be enough to change which model looks best, so thread count and versions belong in the experiment configuration, not left to the machine. Similarly, a known data error is best handled by *measuring* its effect and reporting the number rather than just mentioning it.
