# Handwritten Digit Generation with Deep Generative Models

VAE, MLP GAN, DCGAN and conditional DCGAN (cGAN) on MNIST.

## Results

| Model | FID (lower is better) |
|---|---|
| cGAN | 6.64 |
| DCGAN v2 | 19.57 |
| MLP GAN | 82.56 |
| VAE | 119.87 |

FID is computed with a CNN trained on MNIST (not Inception). Real-vs-real floor: 0.76.

| Classifier training data | Test accuracy |
|---|---|
| Real (54k) | 98.98% |
| cGAN synthetic only (54k) | 97.44% |
| Real (1k) | 94.01% |
| Real (1k) + synthetic (54k) | 97.50% |

The cGAN was trained on 54k real images, so the low-data gain carries their information.

## Run
Open `DL_projet.ipynb` in Google Colab with a T4 GPU. The notebook saves data and weights to Google Drive (`MyDrive/TP_DL`).

## Files
- `DL_projet.ipynb`: code
- `Rapport_DL.pdf`: report

## Authors
Sanae BENTALEB, Bilal BAJOU, Abdelillah ELÂTTARI. Supervised by Prof. Amine Salah (ENS Fès, USMBA).
