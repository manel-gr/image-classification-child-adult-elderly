# Image Classification: Child, Adult and Elderly

## Project Overview

This project aims to develop an image classification system capable of identifying people belonging to three age categories:

- **Child**
- **Adult**
- **Elderly**

The project implements a complete machine learning pipeline, from dataset preparation and image preprocessing to feature extraction, model training, and evaluation.

## Dataset

The project uses the [Child / Adult / Elderly Classification Dataset](https://universe.roboflow.com/kpz2/child-adult-elderly), available on Roboflow.

The dataset contains images annotated using YOLO format.

## Data Processing

The following steps were applied to prepare the dataset:

- Person extraction using YOLO annotations.
- Image resizing to **128 × 128 pixels**, while preserving aspect ratio.
- Image centering on a black background.
- Pixel normalization to the range [0, 1].
- HOG (Histogram of Oriented Gradients) feature extraction.
- RGB color histogram extraction.
- Feature fusion, resulting in **8,196 features per image**.

## Machine Learning Models

Three classification algorithms were implemented and evaluated:

- **K-Nearest Neighbors (KNN)**
- **Decision Tree**
- **Gaussian Naive Bayes**

Hyperparameter optimization was performed for each model to identify the best configuration.

## Test Results

The models were evaluated on the test dataset using Accuracy and Macro F1-score.

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| KNN | **87.73%** | **83.01%** |
| Decision Tree | 72.77% | 61.03% |
| Gaussian Naive Bayes | 49.09% | 36.89% |

### Best Model

KNN achieved the best overall performance with the following configuration:

- Number of neighbors (`k`): 3
- Weighting: `distance`
- Distance metric: `euclidean`

## Technologies & Libraries

- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- OpenCV
- Scikit-learn
- Scikit-image
- Matplotlib
- Seaborn
- Roboflow

## Authors

- Manel Garmachi
- Ranim Cherif

## Academic Year

2026–2027
