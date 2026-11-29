# Pneumonia Detection from Chest X-Rays

NNDL open-ended project by **Nand P Bhojani** (NNM24AM034).

Classifies chest X-rays as NORMAL or PNEUMONIA, comparing a CNN trained from scratch with MobileNetV2 transfer learning.

## Dataset
[Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) by Paul Mooney, CC BY 4.0. Paediatric patients. The notebook downloads it.

The original train and validation folders are merged and re-split about 85:15, grouped by the patient ID in the file name.

## Results (624 test images)

| Metric | CNN | MobileNetV2 |
|---|---|---|
| Accuracy | 0.651 | **0.873** |
| Precision | 0.642 | **0.843** |
| Sensitivity | **0.997** | 0.979 |
| Specificity | 0.073 | **0.697** |
| F1 score | 0.781 | **0.906** |
| ROC-AUC | 0.899 | **0.968** |

The CNN labels almost every image as pneumonia, so its high sensitivity is not useful on its own.

## How to run
1. Open the notebook in Google Colab.
2. Select **Runtime > Change runtime type > T4 GPU**.
3. Select **Runtime > Run all**.

## Limitations
- Data from young children at one source; may not generalise.
- About 30% of normal test images are flagged as pneumonia.
- One training run with one seed.
- Student project, **not a medical diagnostic tool**.
