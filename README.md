# Carbon-Aware Adaptive Multimodal Fusion for Prostate Cancer BCR Prediction

Official reproducibility repository accompanying the manuscript:
**"Carbon-Aware Adaptive Multimodal Fusion for Prostate Cancer Biochemical Recurrence Prediction: Audited 2D--3D Triage, Clinical Incremental Value, and Hardware-Verified Sustainability"**

---

## Key Highlights & Verified Results

| Cohort | Evaluation Protocol | Primary Operating Point | OOF AUROC | Energy / Carbon Reduction |
|---|---|---|---|---|
| **TCIA `PCa_Bx_3D`** ($N=50$, $21{,}955$ paired 2D+3D cubes) | Canonical 5$\times$5 Stratified CV (25 outer / 100 inner folds, 0 leakage) | Adaptive 40.4% 3D Escalation (`Phikon-v1` 2D $\rightarrow$ `Phikon-v1`+`ConvNeXt` `VolDelta`) | **0.768** (matches Always-On 3D `0.768`, $\Delta=0.000$) | **51.7%** mean / **67.3%** median GPU energy saved; **40.9%--60.7%** 24-hr carbon reduction (DE/BD/IN) |
| **TCGA-PRAD** ($N=495$, 7 clinical XML covariates + 2D WSI) | Canonical 5$\times$5 Stratified CV (25 outer folds, 0 leakage) | Adaptive 49.1%--59.6% Clinical$\rightarrow$WSI GMU Escalation | **0.772--0.773** (exceeds Always-On WSI `0.765`, C-index `0.730`) | **40.4%--90.2%** GPU energy saved; **49.4%--72.9%** 24-hr carbon reduction (DE/BD/IN) |
| **Encoder Sensitivity (Task 15)** | Canonical 5$\times$5 CV + Live NVIDIA T4 `pynvml` | `Phikon-v1` (ViT-B/16) vs. `Phikon-v2` (DINOv2 ViT-L/14) | **0.768** vs. `0.689` ($p=0.031$ on Concat) | `Phikon-v2` uses **3.39$\times$** slice energy; `Phikon-v1` Adaptive 40% cuts carbon by **80.7%** vs. Always-On `Phikon-v2` |
| **SimCLR Audit (Task 3)** | Canonical 5-Fold (Seed 42, 0/10 unseen test) | Strictly Inductive 3D SimCLR vs. Transductive SSL & Frozen Backbones | Inductive `0.317` vs. Transductive `0.569` ($\Delta=-0.252$) | 5-fold inductive SSL costs **774.0 kJ** (**37.5$\times$** cohort adaptive inference) |

---

## Repository Structure

```text
Carbon-Aware-Adaptive-Multimodal-Pathology/
├── README.md
├── requirements_lock.txt                                      # Frozen Python/PyTorch environment lock
├── notebooks/
│   ├── 01_Carbon_Aware_Revision_Master_v1_Colab.ipynb         # Tasks 1, 2, 4–12 & 16 (PCa_Bx_3D)
│   ├── 02_TCGA_PRAD_Clinical_Incremental_and_Routing.ipynb    # Tasks 13 & 14 (TCGA-PRAD N=495)
│   ├── 03_Task15_Modern_Foundation_Model_Sensitivity.ipynb    # Task 15 (Phikon-v2 vs Phikon-v1)
│   └── 04_Task3_Inductive_5Fold_3D_SimCLR_Colab.ipynb         # Task 3 (Strictly Inductive 5-Fold SSL)
├── audit/
│   ├── split_manifest_outer_25folds.csv                       # Exact 25 outer fold patient IDs (0 overlap)
│   ├── split_manifest_inner_100folds.csv                      # Exact 100 inner fold patient IDs (0 overlap)
│   ├── canonical_fold_predictions_25folds.csv                 # Raw OOF fold predictions (SHA-256 verified)
│   ├── reconciliation_0768_vs_0779_audit.json                 # Exact 0.768 vs 0.779 reconciliation log
│   ├── artifact_checksums.sha256                              # SHA-256 integrity manifest
│   ├── tcga_split_manifest_25folds.csv                        # TCGA-PRAD 25 outer fold manifest
│   ├── tcga_t4_wsi_energy_telemetry.csv                       # Live T4 pynvml telemetry (ResNet-34 WSI)
│   ├── t4_telemetry_phikon_v2.csv                             # Live T4 pynvml telemetry (Phikon-v2)
│   └── table_*.csv                                            # All publication result tables (Tasks 1–15)
├── paper/
│   ├── main.tex                                               # IEEEtran journal manuscript
│   ├── references.bib                                         # Complete BibTeX bibliography
│   ├── tables/                                                # Auto-generated IEEE LaTeX tables (.tex)
│   └── figures/                                               # 300-DPI publication figures (.pdf/.png)
└── LICENSE
```

---

## Cryptographic Verification (SHA-256)

To verify exact bit-level integrity of the canonical `PCa_Bx_3D` splits and predictions:

```bash
sha256sum -c audit/artifact_checksums.sha256
```

Key verified hashes:
* `canonical_fold_predictions_25folds.csv`: `700e25c688a966773e061a81cca8d14b3b24c27ab31c098a9d243c4093ffab7b`
* `split_manifest_outer_25folds.csv`: `682a97c04b4ad13b2adfc60ef213aa521b0e7bf3a23a0d7dc120a98cdf43edc6`
* `split_manifest_inner_100folds.csv`: `4f3b87ae7117574e6cdb9f14ae7875710f63d58803a0029f4b92b42ab9b940af`

---

## Reproduction Guide

1. **Datasets (Public Access):**
   * `PCa_Bx_3D`: Available from The Cancer Imaging Archive (TCIA) (Xie et al., *Cancer Research*, 2022).
   * `TCGA-PRAD`: Whole-slide images and clinical BCR XML files available via the NCI Genomic Data Commons (GDC) portal.
2. **Environment Setup:**
   ```bash
   pip install -r requirements_lock.txt
   ```
3. **Run Order (Google Colab T4 GPU or Local CUDA GPU):**
   * Run `notebooks/01_Carbon_Aware_Revision_Master_v1_Colab.ipynb` to reproduce Tasks 1, 2, 4--12 and generate all canonical manifests, calibration/safety tables, 24-hour carbon traces, and quantitative ROI audits.
   * Run `notebooks/02_TCGA_PRAD_Clinical_Incremental_and_Routing.ipynb` to parse the 500 TCGA-PRAD XMLs and reproduce Tasks 13--14.
   * Run `notebooks/03_Task15_Modern_Foundation_Model_Sensitivity.ipynb` to extract `owkin/phikon-v2` features and reproduce Task 15.
   * Run `notebooks/04_Task3_Inductive_5Fold_3D_SimCLR_Colab.ipynb` to reproduce the strictly inductive 5-fold 3D SimCLR audit (Task 3).

---

## License & Citation

This codebase is released under the MIT License for academic and research reproducibility. Raw patient biopsy images and clinical XML files remain governed by their respective TCIA and NCI GDC data-use agreements.
