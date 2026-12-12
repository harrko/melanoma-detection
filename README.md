# Melanoma Detection

Can a model classify skin lesions better if it sees only the mole, without the surrounding skin? This project tests that in two steps: one model finds the mole and cuts it out, and a second model classifies what is left into 8 types of skin lesion, including melanoma.

In our tests, removing the background improved classification slightly.

## How it works

1. **Segmentation** (`Segmentation.ipynb`): a U-Net with an EfficientNet-B5 encoder, trained on the HAM10000 dataset, marks which pixels belong to the mole. Everything else is masked out.
2. **Classification** (`Classifier.ipynb`): an EfficientNet-B5 looks at the masked image. A small second network adds the lesion's width, height and size, and both are combined for the final prediction.

## Results on the test set

**Segmentation:** Dice loss 0.049, so the predicted and true mole areas overlap by about 95% (Dice score).

**Classification:** 83.9% accuracy. AUC by class (1.0 is perfect, 0.5 is guessing):

| Class | AUC |
|---|---|
| Actinic keratosis (AK) | 0.965 |
| Basal cell carcinoma (BCC) | 0.982 |
| Benign keratosis (BKL) | 0.949 |
| Dermatofibroma (DF) | 0.969 |
| **Melanoma (MEL)** | **0.918** |
| Melanocytic nevus (NV) | 0.959 |
| Squamous cell carcinoma (SCC) | 0.944 |
| Vascular lesion (VASC) | 0.949 |

Melanoma is the hardest class for the model. It is also the one where a miss matters most, so accuracy alone would be the wrong way to judge it.

## About the notebooks

- They were run on Google Colab with a GPU and are kept as a record of the work. The images and trained models are not included, and the file paths point to the original Google Drive folders.
- Built with PyTorch, segmentation_models_pytorch and EfficientNet-PyTorch.
- This project grew out of a team project at Stanford. The code in this repository is mine.
- This is a study project, not a medical tool.
