# SecureUnlearn

### Secure multimodal machine-unlearning research prototype

**Capstone Project · CPG 2026-86 · Thapar Institute of Engineering and Technology, Patiala**

> Can a system check a multimodal deletion request for suspicious image manipulations before it reaches an unlearning workflow? SecureUnlearn explores that question with complementary CLIP-based signals, an explainable voting rule, and a separately evaluated unlearning experiment.

![Project status](https://img.shields.io/badge/status-research%20prototype-355C7D)
![Experiments](https://img.shields.io/badge/experiments-notebooks-6C9A8B)
![Scope](https://img.shields.io/badge/scope-screening%20%2B%20unlearning-D8A657)

## What this project does

SecureUnlearn studies two related but **not yet integrated** parts of a secure multimodal machine-unlearning workflow:

1. **Request screening prototype:** four image and image-caption signals analyze a submitted example using a frozen CLIP ViT-B/32 screening snapshot. The final experiment combines binary flags from S1, S5, S7, and S8. Two or more positive votes send an example to security review.
2. **Downstream unlearning study:** a separate notebook evaluates forgetting and retention using OpenCLIP ViT-B/16. Its results are reported independently; the dashed downstream connection in the report diagram is proposed, and integration remains pending.

The system is a research prototype. A screening pass does not establish that a deletion request is authorized, and it does not prove that a model has forgotten the requested data. Authorization, target verification, human review, and a forgetting/retention audit remain necessary.

## Why it matters

Multimodal models learn associations between images and text. A deletion request may be valid, but a manipulated or unauthorized request could cause unnecessary disruption if it is accepted without checks. At the same time, overly sensitive screening can flag ordinary inputs. This project explores a review-first approach that combines multiple interpretable signals and measures the trade-off between attack detection and clean-input false alarms.

## Workflow

```mermaid
flowchart TD
    A[Image and caption request] --> B[Validate authorization separately]
    B --> C[Frozen CLIP ViT-B/32 screening snapshot]
    C --> D1[S1 Cross-modal consistency]
    C --> D2[S5 Resize consistency]
    C --> D3[S7 Multi-layer consistency]
    C --> D4[S8 Gradient sensitivity]
    D1 --> E[Sum four binary flags]
    D2 --> E
    D3 --> E
    D4 --> E
    E --> F{At least 2 votes?}
    F -->|Yes| G[Hold for security review]
    F -->|No| H[Pass screening; verify request and target]
    H -. Separate experiment; integration pending .-> I[OpenCLIP ViT-B/16 unlearning study]
    I -.-> J[Forgetting and retention audit]
```

Each signal returns 0 or 1. The displayed agreement score is `25 × positive votes` on a 0–100 scale. It is an **agreement score, not a calibrated probability** of poisoning.

## Results at a glance

### Screening experiment

On the inspected test subset of 80 clean images and 80 images for each of FGSM, PGD, and BIM:

| Minimum positive votes | Clean false-positive rate | FGSM detected | PGD detected | BIM detected |
|---:|---:|---:|---:|---:|
| 1 | 10.00% | 100% | 100% | 100% |
| **2 (selected prototype rule)** | **1.25%** | **100%** | **100%** | **100%** |
| 3 | 0% | 95% | 100% | 100% |
| 4 | 0% | 32.5% | 90% | 91.25% |

At the two-vote rule, the per-family confusion matrices show 80/80 attacks detected, with 79/80 clean examples passing. The same clean set is reused for each attack-family panel, so the one clean false positive is one image, not three distinct images.

**Important evaluation limits:** these are retrospective results on a previously inspected subset, with only four identities represented. They do not establish performance on unseen identities or real-world requests. A fresh identity-disjoint evaluation and independent threshold selection are needed before making generalization claims.

### Separate unlearning experiment

The OpenCLIP ViT-B/16 notebook reports that the MultiDelete-aligned run changes deletion-target matched similarity from **0.3476 to 0.3435**, while target image-to-text Recall@1 changes from **0.905 to 0.908**. Retain-test image-to-text Recall@1 remains about **0.940**. These results indicate retention is preserved in this run, but the measured target metrics show **limited forgetting**. The retain-only retraining result is a comparison reference, not proof of certified erasure.

## Repository layout

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   └── REPORT.pdf
└── notebooks/
    ├── 01_dataset_inspection.ipynb
    ├── 02_generate_adversarial_examples_NB05A.ipynb
    ├── 03_signal_S1_cross_modal.ipynb
    ├── 04_signal_S2_PCA_audit.ipynb
    ├── 05_signal_S3_GMM_audit.ipynb
    ├── 06_signal_S4_DCT_audit.ipynb
    ├── 07_signal_S5_resize_robustness.ipynb
    ├── 08_signal_S6_caption_ranking.ipynb
    ├── 09_signal_S7_multilayer.ipynb
    ├── 10_signal_S8_gradient_sensitivity.ipynb
    ├── 11_NB10_calibrated_top_two_fusion.ipynb
    ├── 12_NB11_final_two_of_four_voting.ipynb
    └── 13_CLEAR_multimodal_unlearning_experiment.ipynb
```

## Notebook guide

| Notebook | Purpose |
|---|---|
| `01_dataset_inspection` | Inspect retain, forget, and perturbed splits; review example image-caption records. |
| `02_generate_adversarial_examples_NB05A` | Generate and inspect FGSM and PGD image perturbations and their measured similarity changes. |
| `03_signal_S1_cross_modal` | Explore the cross-modal image-caption screening signal. |
| `04_signal_S2_PCA_audit` | Audit PCA-based feature drift as an exploratory signal. |
| `05_signal_S3_GMM_audit` | Audit GMM-based feature anomaly detection. |
| `06_signal_S4_DCT_audit` | Audit DCT/frequency-based image anomaly features. |
| `07_signal_S5_resize_robustness` | Evaluate resize consistency and robustness, including benign-corruption checks. |
| `08_signal_S6_caption_ranking` | Explore image-caption ranking margin as an additional signal. |
| `09_signal_S7_multilayer` | Evaluate multi-layer consistency and transformations. |
| `10_signal_S8_gradient_sensitivity` | Evaluate input-gradient sensitivity. |
| `11_NB10_calibrated_top_two_fusion` | Reconstruct signal scores and explore calibrated top-two risk fusion. |
| `12_NB11_final_two_of_four_voting` | Evaluate the final S1/S5/S7/S8 binary vote rule, thresholds, and confusion matrices. |
| `13_CLEAR_multimodal_unlearning_experiment` | Separately compare unlearning approaches and forgetting/retention metrics with OpenCLIP ViT-B/16. |

For the presentation, the most direct path is **01 → 02 → 12 → 13**, followed by `docs/REPORT.pdf` for the workflow diagram and full report.

## Running the notebooks

The notebooks were developed for a Google Colab-style workflow and may expect Google Drive folders, model checkpoints, cached encoders, or datasets that are not included in this repository. Open a notebook in Colab, connect the runtime, review its configuration/path cells, and provide the required data and checkpoints in your own authorized storage before running it. Start with `01_dataset_inspection.ipynb` to understand the expected split structure.

The notebooks contain their own setup/configuration cells. A baseline package list is provided in [`requirements.txt`](requirements.txt), but exact package versions and accelerator availability may affect reproducibility. Some cells download pretrained model weights and require network access from the notebook runtime.

## Data and privacy

This repository contains the supplied notebooks and project report, not the underlying image datasets, model weights, or generated attack collections. These files are intentionally excluded because they may be large, licensed, or tied to private Drive paths. Do not commit personal data, private datasets, credentials, API keys, or model checkpoints.

## Limitations and next steps

- Test on fresh, identity-disjoint data and select thresholds without inspecting the final test set.
- Evaluate more identities, attack strengths, attack families, and benign image transformations.
- Calibrate scores on a dedicated validation set and report confidence intervals.
- Improve forgetting while measuring retain utility and auditing the requested target.
- Integrate screening, authorization, target verification, human review, unlearning, and post-unlearning audits into a controlled end-to-end system.

## Technology

Python · PyTorch · CLIP/OpenCLIP · Transformers · NumPy · pandas · scikit-learn · Pillow · Matplotlib · Google Colab/Drive

## Team and acknowledgements

**Team:** Jayant Singh Khanna (102303226), Sakshi (102303214), Harina Malhotra (102303232), Soham Gupta (102306001), and Simarpreet Singh (102306053)  
**Mentor:** Dr. Maninder Kaur, Associate Professor  
**Institution:** Thapar Institute of Engineering and Technology, Patiala  
**Project:** CPG 2026-86

We thank our mentor and institute for their guidance and support.

## Citation

If you use or discuss this work, please cite the project as:

> Jayant Singh Khanna, Sakshi, Harina Malhotra, Soham Gupta, and Simarpreet Singh. *Secure Multimodal Machine Unlearning: Defending Against Poisoned Forget Requests*. Capstone Project, CPG 2026-86, Thapar Institute of Engineering and Technology.

## License

No open-source license has been specified yet. Until a license is added, all rights remain with the project authors; reuse and redistribution should not be assumed to be permitted.
