# Make Circles Classification using PyTorch

This project demonstrates binary classification on the `make_circles` dataset using a deep neural network built with PyTorch.

## 🔹 Dataset
- Non-linearly separable circular data
- Generated using `sklearn.datasets.make_circles`

## 🔹 Model Architecture
- Input: 2 features
- Hidden Layers: Fully connected + ReLU
- Output: Binary classification (logits)

## 🔹 Training
- Loss: BCEWithLogitsLoss
- Optimizer: Adam
- Accuracy: ~95%+

## 🔹 Visualization
- Raw data (before training)
- Learned decision boundary (after training)

## 🔹 Tech Stack
- Python
- PyTorch
- Scikit-learn
- Matplotlib

## 🔹 How to Run
```bash
python train.py
python visualize.py
