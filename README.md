# MatBench mp_gap Baseline: RF vs XGBoost

Benchmarking Random Forest and XGBoost for band gap prediction on the [MatBench](https://matbench.materialsml.org/) `matbench_mp_gap` dataset, with out-of-fold (OOF) cross-validation and a downstream candidate screening list.

---

## Task

Predict the DFT-computed band gap (eV) of inorganic materials from composition-based features, using the `matbench_mp_gap` dataset (~106k materials from the Materials Project).

**Features:** Magpie composition features (generated via `matminer`)  
**Target:** Band gap in eV  
**Validation:** 5-fold cross-validation with Out-of-Fold (OOF) predictions

---

## Models & Results

| Model | MAE (eV) | RMSE (eV) | MAPE (%) |
|-------|----------|-----------|----------|
| Random Forest | **0.3281** | 0.5973 | 7.41 |
| XGBoost (tuned) | 0.3470 | **0.5897** | 7.63 |

> Metrics are computed by Matbench from the recorded 5-fold task splits(lower is better).
> OOF scatter plots below are generated from out-of-fold predictions during 5-fold cross-validation.

![RF Parity Plot](outputs/oof_pred_vs_true_rf.png)
![XGB Parity Plot](outputs/oof_pred_vs_true_xgb.png)
![XGB MAE Curve Fold 1](outputs/xgb_mae_curve_fold_1.png)

### Key observations from OOF scatter plots

- **RF** achieves lower MAE overall, but shows a characteristic "shrinkage" pattern — predictions cluster toward the mean, systematically **underestimating high band gap** materials (true > 7 eV).
- **XGBoost** achieves lower RMSE, indicating better handling of large-variance predictions in the mid-to-high range. However, it produces **negative predicted values** for a subset of near-zero band gap materials (metals/semimetals), driving its MAE slightly above RF.
- Both models struggle at the low end (true ≈ 0 eV). The near-zero region contains metals and semimetals whose feature distributions differ substantially from typical semiconductors, representing an out-of-distribution challenge for composition-only models.

---

## Model Comparison Analysis

The RF vs XGBoost performance difference reflects a fundamental trade-off between **bias and variance** in the two algorithms:

**Random Forest** averages many independent decision trees. This averaging smooths predictions toward the training mean, which reduces variance but introduces systematic bias at the tails of the distribution. For mp_gap, this manifests as over-prediction of low band gap materials and under-prediction of high band gap insulators.

**XGBoost** fits residuals sequentially (boosting), allowing it to correct systematic errors in the mid-range. This results in tighter overall RMSE. However, in the near-zero region (metals), the residual-correction mechanism can overshoot, producing physically implausible negative predictions. This suggests the model has not learned the physical constraint that band gap ≥ 0 eV, and that composition features alone are insufficient to distinguish true metals from narrow-gap semiconductors at this boundary.

**Implication for candidate screening:** XGBoost is preferred for mid-range semiconductor targets (0.5–3.0 eV), while RF may be more conservative and reliable for very wide-gap insulators. Neither model is suitable for metal/semimetal classification without additional structural features.

---

## Candidate Screening

Materials predicted by **both models** to have a band gap in the range **0.5–3.0 eV** (relevant for photovoltaic and optoelectronic applications) were extracted as candidates.

- Candidates list: `outputs/candidates_gap_0.5_3.0eV_list.csv`
- High-error cases (top 50 by absolute error): `outputs/abs_err_top50_rf.csv`, `outputs/abs_err_top50_xgb.csv`

---

## How to Reproduce

1. Clone this repository:
   git clone https://github.com/samuel-cmd79/matbench-mp-gap-baseline-public.git

2. Create conda environment:
   conda env create -f environment.yml      # flexible version
   # or for exact reproducibility:
   conda env create -f environment.lock.yml

3. Launch notebook:
   jupyter notebook matbench_mp_gap_baseline.ipynb
   Then open and run the main notebook in order.

Note: MatBench will automatically download the mp_gap dataset on first run.

---
## Repository Structure

```
matbench_mp_gap_baseline/
├── README.md
├── notebooks/          # Training and evaluation code
├── outputs/
│   ├── oof_pred_vs_true_rf.png
│   ├── oof_pred_vs_true_xgb.png
│   ├── xgb_mae_curve_fold_*.png     # Early stopping curves
│   ├── metrics_rf.txt
│   ├── metrics_xgb.txt
│   ├── candidates_gap_0.5_3.0eV_list.csv
│   └── abs_err_top50_*.csv
```

---

## Notes

- XGBoost was tuned with early stopping (200 rounds patience, η=0.03, max_depth=6, best iteration ~8000 rounds on fold 1).
- RF used default scikit-learn parameters with `n_estimators=100`.
- v1 release: a reproducible baseline + screening workflow. Further iterations will refine generalization and analysis.
