# 🧠 Neural Network From Scratch

> A fully-connected neural network built from first principles using only **NumPy**.
>
> No TensorFlow. No PyTorch. No high-level abstractions.
>
> Just linear algebra, calculus, and gradient descent.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![NumPy](https://img.shields.io/badge/NumPy-Only-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## 📖 Overview

This project implements a feedforward neural network completely from scratch to classify handwritten digits from the MNIST dataset.

The goal is not merely achieving high accuracy—it is understanding exactly what happens during training:

* How neurons transform information
* How gradients are computed
* How backpropagation updates parameters
* Why activation functions matter
* How optimization drives learning

Every component is implemented manually using NumPy, exposing the mathematical foundations hidden by modern deep-learning frameworks.

---

## ✨ Features

### Neural Network Core

* Dense (fully-connected) layers
* Custom weight initialization
* Forward propagation
* Backpropagation
* Mini-batch training support
* Gradient descent optimization

### Activation Functions

* ReLU
* Sigmoid
* Softmax

### Loss Functions

* Cross-Entropy Loss
* Categorical Classification

### Training Utilities

* Accuracy tracking
* Loss monitoring
* Validation evaluation
* Parameter checkpointing

### Visualization

* Training loss curves
* Accuracy curves
* Prediction examples

---

## 🏗 Architecture

Example architecture used for MNIST:

```text
Input Layer (784)
        │
        ▼
Hidden Layer (128)
      ReLU
        │
        ▼
Output Layer (10)
     Softmax
```

### Dimensions

```text
X         : (784 × m)

W1        : (128 × 784)
b1        : (128 × 1)

A1        : (128 × m)

W2        : (10 × 128)
b2        : (10 × 1)

A2        : (10 × m)
```

where:

* m = batch size
* 784 = 28×28 image pixels
* 10 = digit classes (0–9)

---

## 🔬 Mathematical Foundations

### Forward Propagation

Hidden Layer:

```math
Z^{[1]} = W^{[1]}X + b^{[1]}
```

```math
A^{[1]} = ReLU(Z^{[1]})
```

Output Layer:

```math
Z^{[2]} = W^{[2]}A^{[1]} + b^{[2]}
```

```math
A^{[2]} = Softmax(Z^{[2]})
```

---

### Cross Entropy Loss

```math
L = -\frac{1}{m}
\sum y \log(\hat{y})
```

---

### Backpropagation

Output Gradient:

```math
dZ^{[2]} = A^{[2]} - Y
```

Weight Gradient:

```math
dW^{[2]} = \frac{1}{m} dZ^{[2]}A^{[1]T}
```

Bias Gradient:

```math
db^{[2]} = \frac{1}{m}\sum dZ^{[2]}
```

The same process is recursively applied to hidden layers using the chain rule.

---

## 🚀 Training Pipeline

```text
Initialize Parameters
          │
          ▼
 Forward Propagation
          │
          ▼
    Compute Loss
          │
          ▼
 Backward Propagation
          │
          ▼
  Gradient Descent
          │
          ▼
    Repeat...
```

---

## 📊 Results

| Metric           | Value            |
| ---------------- | ---------------- |
| Dataset          | MNIST            |
| Training Samples | 60,000           |
| Test Samples     | 10,000           |
| Architecture     | 784 → 128 → 10   |
| Optimizer        | Gradient Descent |
| Accuracy         | ~90–95%          |

Training converges steadily despite using only handcrafted implementations.

---

## 📈 Example Learning Curve

```text
Epoch 1    Accuracy: 78%
Epoch 5    Accuracy: 87%
Epoch 10   Accuracy: 91%
Epoch 20   Accuracy: 94%
```

---

## 📂 Project Structure

```text
NN-from-Scratch/
│
├── data/
│   └── mnist/
│
├── src/
│   ├── layers.py
│   ├── activations.py
│   ├── losses.py
│   ├── network.py
│   ├── optimizers.py
│   └── utils.py
│
├── train.py
├── evaluate.py
├── requirements.txt
└── README.md
```

---

## ⚙ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/NN-from-Scratch.git
cd NN-from-Scratch
```

Install dependencies:

```bash
pip install -r requirements.txt
```

or

```bash
pip install numpy matplotlib
```

---

## 🏃 Training

Run training:

```bash
python train.py
```

Evaluate:

```bash
python evaluate.py
```

---

## 🧪 Example Prediction

```text
Input Image:

7

Network Output:

[0.00, 0.01, 0.00, 0.00,
 0.00, 0.00, 0.02, 0.96,
 0.01, 0.00]

Prediction: 7
```

---

## 🎯 Why Build Neural Networks From Scratch?

Frameworks like PyTorch and TensorFlow make building models easy—but they hide the mechanics.

Implementing everything manually develops intuition for:

* Matrix calculus
* Chain rule differentiation
* Numerical stability
* Optimization dynamics
* Deep learning fundamentals

This project focuses on understanding before abstraction.

---

## 🔮 Future Improvements

### Optimizers

* SGD + Momentum
* RMSProp
* Adam

### Regularization

* Dropout
* L1/L2 Regularization
* Batch Normalization

### Architectures

* Deep Neural Networks
* CNNs
* Residual Connections

### Engineering

* Model serialization
* Config files
* Unit tests
* Experiment tracking

---

## 📚 References

* Neural Networks and Deep Learning — Michael Nielsen
* Deep Learning — Ian Goodfellow
* Stanford CS231n
* Andrew Ng Machine Learning Specialization

---

## ⭐ Support

If you found this project useful, consider giving it a star.

It helps others discover the project and motivates future improvements.
