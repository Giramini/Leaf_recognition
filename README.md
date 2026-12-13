# Leaf Recognition

**English** | [Tiếng Việt](README.vi.md)

Plant species classification from leaf images, using hand-crafted features (shape, color, texture, veins), PCA and a Probabilistic Neural Network (PNN). Built as two university course projects at VNUHCM - University of Science.

## Pipeline
Leaf image → segmentation → feature extraction → scaling → PCA → PNN → species

## Versions
| | Ver1 (Data Mining) | Ver2 (Image Processing and Analysis) |
|---|---|---|
| Image size | 800×600 | 400×300 |
| Segmentation | Otsu + morphology | Adaptive threshold + morphology |
| Shape descriptor | Generic Fourier Descriptor | Geometric ratios + Hu moments |
| Features | 53 | 43 |
| Implementation | NumPy PNN | Vectorized PyTorch PNN (GPU optional), parallel feature extraction |
| Accuracy on Foliage (PNN + PCA) | 88.42% | 93.17% |

## Results on the Foliage dataset
About 6,000 images, 60 species, 80/20 stratified split.

| Method | Accuracy |
|---|---|
| KNN + HOG (Ver1) | 85.83% |
| KNN, k=1 (Ver1) | 87.75% |
| PNN + PCA (Ver1) | 88.42% |
| PNN without PCA (Ver1) | 88.92% |
| SVM + HOG (Ver1) | 89.25% |
| **PNN + PCA (Ver2)** | **93.17%** |

**Note:** PCA size and sigma were selected on the test split (and Ver2 fits the scaler and PCA on all data), so these figures are likely optimistic.

## Repository structure
- `Ver1(NDM)/`: notebook, report and slides (in Vietnamese)
- `Ver2(PTXLA)/`: notebook, report and slides (in Vietnamese)

## How to run
```bash
pip install -r requirements.txt
```
- **Ver1:** place the Foliage dataset in `Dataset/<species>/*.tif` next to the notebook.
- **Ver2:** written for Kaggle. Attach the dataset and set `DATASET_PATH` in the notebook (default `/kaggle/input/dataset/Dataset`).

## Authors
- Trần Minh Trí
- Đinh Võ Công Danh

## References
- A. Kadir, L. E. Nugroho, A. Susanto, P. I. Santosa. "Leaf Classification Using Shape, Color, and Texture Features." *International Journal of Computer Trends and Technology*, pp. 225-230, 2011.
- Le Thi Ngoc Trang. [Leaf Classification Project](https://github.com/Le-Thi-Ngoc-Trang-1209/Leaf_classification). GitHub, 2024.
- M.-K. Hu. "Visual Pattern Recognition by Moment Invariants." *IRE Transactions on Information Theory*, 8(2), pp. 179-187, 1962.

The full reference list is in the project reports in this repository: [Ver1](Ver1%28NDM%29/Nhom18_BaoCaoCuoiKy_NDM.pdf), [Ver2](Ver2%28PTXLA%29/Nhom17_BaoCaoCuoiKy_Report_PT%26XLA.pdf).
