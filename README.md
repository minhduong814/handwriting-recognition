# Handwriting Recognition Project

This project demonstrates a simple yet effective approach to handwriting recognition using the k-Nearest Neighbors (kNN) algorithm with weighted distances. The model is trained to recognize handwritten digits and simple doodles.


## Technologies Used

* **Python**
* **scikit-learn:** For implementing the kNN algorithm.
* **NumPy:** For numerical operations.
* **Matplotlib:** For data visualization.

## Project Workflow

### 1. Data Preparation
The project uses two datasets:
* **MNIST:** A standard dataset of handwritten digits (0-9).
* **Quick, Draw! (Doodle):** A dataset of simple doodles, used to diversify the model's recognition capabilities beyond just digits.

Images from both datasets are preprocessed by resizing and flattening them into a consistent format suitable for the kNN algorithm.

### 2. Model
The core of this project is the **k-Nearest Neighbors (kNN)** algorithm.
* **kNN:** A non-parametric, lazy learning algorithm that classifies new data points based on the majority class of their 'k' nearest neighbors in the training set.
* **Weighted kNN:** This version assigns more importance (weight) to neighbors that are closer to the new data point, leading to more accurate predictions.

### 3. Training and Evaluation
The model is trained on a combined dataset of preprocessed MNIST digits. Performance is evaluated using a held-out test set to measure the model's accuracy.

### 4. Results
The weighted kNN model achieves a good level of accuracy on this classification task, demonstrating its effectiveness for a basic image recognition problem.

## Future Work
I intend to build a neural network to improve the accuracy, aiming for an absolute level of precision. Other modern deep learning architectures will also be considered.
