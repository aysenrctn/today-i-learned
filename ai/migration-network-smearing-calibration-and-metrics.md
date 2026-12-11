# 🤖 Artificial Intelligence: Log-Scale Bias Correction (Smearing), Temporal Splits & Metric Calibration

Today, I resolved critical modeling logic discrepancies in the migration network pipeline, aligned temporal train/validation/shock boundaries with the formal research proposal, and introduced Duan's smearing calibration for unbiased flow predictions.

### 🚀 Key Technical Deliverables
* **Temporal Boundary Alignment:** Fixed a train/test split mismatch where structural shock year data (`2020`) was inadvertently included in the training window (`2009–2019` baseline), isolating the shock regime to prevent temporal data leakage.
* **Validation-Set Smearing Calibration:** Implemented a multiplicative smearing correction factor computed strictly on validation years (`2021–2022`) to eliminate log-to-linear retransformation bias (`y_pred_flow`), avoiding overfitting distortion that occurs when computing calibration factors on training splits.
* **Backward-Compatible Schema Evolution:** Appended the calibrated flow column (`y_pred_flow`) to `predictions.csv` while preserving all existing columns to maintain zero-breakage compatibility with downstream teammate evaluation scripts.
* **Expanded Evaluation & README Documentation:** Added $R^2$ scoring alongside Common Part of Commuters (CPC) and Top-5% MAE recalculated on calibrated flow counts, updating repository documentation to reflect the revised experimental protocol.

### 💡 Insight
Tree-based models trained on log-transformed targets systematically underpredict aggregate totals when exponentiated back to linear scale. Computing a smearing calibration multiplier on out-of-sample validation data—rather than in-sample training folds—corrects macro-level volume bias without overfitting to training residuals.
