 ## Multi-Class Classification Using Fully Connected Neural Network (MNIST)

## 📌 Overview

This project implements a **Fully Connected Neural Network (FCNN)** for **multi-class digit classification** using the MNIST dataset.  

The main goal is to **analyze and compare different backpropagation optimizers** in terms of:

- Convergence behavior  
- Training error curves  
- Training and validation accuracy  
- Final classification performance  

Five digit classes from MNIST were selected, and multiple neural network architectures were evaluated.

---

## 🎯 Objectives

- Perform multi-class classification on MNIST.
- Implement FCNN models with varying depths.
- Compare the following optimizers:

  - Stochastic Gradient Descent (SGD)  
  - Batch Gradient Descent  
  - SGD with Momentum (Generalized Delta Rule)  
  - Nesterov Accelerated Gradient (NAG)  
  - RMSProp  
  - Adam  

- Study convergence speed and accuracy.
- Select the best architecture and optimizer based on validation performance.

---

## 📊 Dataset

- MNIST handwritten digits (28 × 28 grayscale images)
- Each image flattened into a 784-dimensional vector
- Five digit classes selected

### Data Split

| Set | Percentage |
|------|-----------|
| Training | 80% |
| Testing | 20% |

---

## 🧠 Network Architectures

Three FCNN architectures were evaluated:

### Architecture 1
- Input: 784 neurons  
- Hidden Layers: 256 → 128 → 64  
- Output: 5 neurons (Softmax)

### Architecture 2
- Hidden Layers: 512 → 256 → 128 → 64  

### Architecture 3
- Hidden Layers: 512 → 256 → 128 → 64 → 32  

### Common Settings
- Activation: ReLU (hidden), Softmax (output)
- Loss Function: Cross-Entropy

---

## ⚙️ Training Configuration

- Learning Rate: 0.001  
- Momentum: 0.9  
- RMSProp β: 0.99  
- Adam β1, β2: 0.9, 0.999  
- ε: 1e-8  
- Batch Size:  
  - 1 (SGD variants)  
  - Full batch (Batch GD)  

Same initial weights were used for fair optimizer comparison.

---

## 📈 Experiments & Observations

### Convergence

- Batch Gradient Descent converged fastest for deeper models due to full-batch stability.
- Adaptive optimizers required more epochs but achieved better accuracy.

### Training Behavior

- SGD shows noisy convergence.
- Momentum and NAG smooth gradients and reduce oscillations.
- RMSProp stabilizes learning via adaptive learning rates.
- Adam provides smooth and fast convergence.
- Batch GD converges quickly but generalizes poorly.

---

## ✅ Results Summary

Based on validation accuracy:

- **Best Architecture:** 3 Hidden Layers  
- **Best Optimizer:** Momentum  
- **Validation Accuracy:** 97.6%  
- **Training Accuracy:** ~99.9%  
- **Test Accuracy:** ~97.6%  

Confusion matrices for both training and testing are included in the report.

---

## 🏆 Final Conclusion

- Momentum achieved the best balance between convergence speed and accuracy.
- Adam showed the fastest convergence overall.
- Deeper architectures improved representation but increased training time and risk of overfitting.
- Architecture with 3 hidden layers provided the best overall performance.


