# Sports Image Classification

CS432 Artificial Intelligence Project - Qassim University.

## Overview

This project classifies images into 100 different sports using two approaches:

- HOG + Support Vector Machine (SVM).
- ResNet18 using transfer learning.

## Dataset

The dataset contains 14,492 images after preprocessing and cleaning.

[Download Dataset](https://www.kaggle.com/datasets/gpiosenka/sports-classification)

Download and extract the dataset into the `data/` directory.

## Results

| Metric | SVM | ResNet18 |
|---|---:|---:|
| Accuracy | 27.00% | 84.80% |
| Precision | 24.87% | 87.44% |
| Recall | 27.00% | 84.80% |
| F1-score | 23.16% | 84.21% |

## Installation

`pip install -r requirements.txt`

Open `notebook/CS432_Project.ipynb` and run the cells in order.

For the final image prediction example, add your own sports image as `data/sample.jpg`.

## Technologies

Python, PyTorch, Scikit-learn, Pandas, NumPy, Matplotlib and Jupyter Notebook.