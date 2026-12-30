# Apple and Orange Classification Using Deep Learning

## Project Overview

This project implements binary image classification to distinguish between apples and oranges using deep learning techniques.

Developed as part of the Artificial Intelligence and Deep Learning (COMP 20037) module at Middle East College.

## Dataset

A balanced subset of 1,200 images was selected from the Fruits-360 dataset.

- Training: 800 images
- Validation: 200 images
- Testing: 200 images

Class labels:
- Apple: 0
- Orange: 1

Dataset source:
https://github.com/fruits-360/fruits-360-100x100

Dataset credit: Fruits-360 by Mihai Oltean.

Selected images were grouped into Apple and Orange classes.

Dataset license: CC BY-SA 4.0
https://creativecommons.org/licenses/by-sa/4.0/
## Models Implemented

- Original Convolutional Neural Network (CNN)
- Improved CNN using Dropout
- Pre-trained ResNet50 using Transfer Learning

## Technologies Used

- Python
- TensorFlow and Keras
- Scikit-learn
- Pandas
- Matplotlib and Seaborn
- Google Colab

## Model Performance

| Model | Test Accuracy | Test Loss | Precision | Recall | F1-Score |
|---|---|---|---|---|---|
| Original CNN | 100% | 5.6325e-05 | 1.00 | 1.00 | 1.00 |
| Improved CNN | 100% | 5.3441e-07 | 1.00 | 1.00 | 1.00 |
| ResNet50 | 100% | 2.4365e-06 | 1.00 | 1.00 | 1.00 |

## How to Run

1. Open Apple_Orange_Classification.ipynb in Google Colab.
2. Upload fruits360_selected.zip to the Colab session.
3. Run the notebook cells in order.

## Conclusion

All three models achieved 100% test accuracy on the selected dataset. The improved CNN achieved the lowest test loss. Further testing on images captured under different real-world conditions is recommended to evaluate generalisation.

## Author

Rakan Alwardi

Middle East College
