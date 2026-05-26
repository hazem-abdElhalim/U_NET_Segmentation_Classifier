# 🚗 Carvana Image Segmentation using U-Net

A deep learning project for **semantic image segmentation** using a custom implementation of **U-Net** in PyTorch. The model is trained on the Carvana Car Masking Dataset to accurately segment vehicles from background images at the pixel level.

---

## 📌 Project Overview

This project focuses on binary semantic segmentation, where the goal is to classify each pixel as either:

- Car 🚗
- Background 🌄

The model is built from scratch using the U-Net architecture and trained on the Carvana dataset. The complete pipeline includes data preprocessing, dataset creation, model implementation, training, evaluation, and prediction visualization.

---

## 🎯 Objectives

- Build U-Net from scratch using PyTorch.
- Perform pixel-wise image segmentation.
- Learn encoder-decoder architectures.
- Evaluate segmentation performance using appropriate metrics.
- Visualize predicted masks against ground truth masks.

---

## 🏗️ Model Architecture

The network follows the classical U-Net design:

```text
Input Image
      ↓
Encoder
      ↓
Bottleneck
      ↓
Decoder
      ↓
Segmentation Mask
```

### Main Components

- Double Convolution Blocks
- Max Pooling Layers
- Skip Connections
- Transposed Convolutions
- Batch Normalization
- Dropout Regularization

---

## 📊 Dataset

### Carvana Image Masking Challenge

The dataset contains car images along with corresponding segmentation masks.

#### Data Split

| Set | Percentage |
|------|-----------|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

---

## 🔄 Data Preprocessing

The following preprocessing steps are applied:

- Resize images to **256 × 256**
- Convert images to tensors
- Normalize using ImageNet statistics
- Convert masks into binary segmentation masks

---

## 🧠 Training Pipeline

```text
Images
   ↓
Dataset Class
   ↓
DataLoader
   ↓
U-Net Model
   ↓
Loss Function
   ↓
Optimizer
   ↓
Training Loop
   ↓
Evaluation
```

---

## 📈 Evaluation Metrics

The model can be evaluated using segmentation-specific metrics such as:

- Dice Coefficient
- Dice Loss
- IoU (Intersection over Union)
- Pixel Accuracy

---

## 🛠️ Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- PIL (Pillow)
- Scikit-Learn

---

## 🚀 Features

✅ Custom U-Net Implementation

✅ End-to-End Segmentation Pipeline

✅ Data Augmentation & Preprocessing

✅ Train / Validation / Test Splitting

✅ Visualization of Images and Masks

✅ GPU Compatible Training

✅ Modular and Readable Code Structure

---

## 📷 Example Workflow

```text
Original Image
      ↓
U-Net
      ↓
Predicted Mask
      ↓
Segmented Car
```

---

## 📚 Learning Outcomes

This project demonstrates practical experience in:

- Semantic Segmentation
- U-Net Architecture
- Computer Vision
- Deep Learning with PyTorch
- Image Preprocessing
- Model Evaluation

---

## 🔮 Future Improvements

- U-Net++ Implementation
- Attention U-Net
- Transfer Learning Backbones
- Mixed Precision Training
- Hyperparameter Optimization
- Streamlit Deployment
- Real-Time Segmentation Inference

---

## 📄 License

This project is intended for educational, research, and portfolio purposes.