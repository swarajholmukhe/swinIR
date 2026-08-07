# SwinIR: Image Super-Resolution using Swin Transformer

## 📌 Overview

This project is an implementation and exploration of **SwinIR (Image Restoration Using Swin Transformer)**, a deep learning model designed for high-quality image restoration tasks such as image super-resolution, denoising, and JPEG compression artifact reduction.

The project focuses on understanding the architecture of SwinIR, its implementation, training pipeline, inference process, and evaluation metrics.

---

## 🚀 Features

- Image Super-Resolution (Classical SR)
- Deep feature extraction using Swin Transformer blocks
- Residual Swin Transformer Blocks (RSTB)
- Shifted Window Multi-Head Self Attention (SW-MSA)
- Bicubic image preprocessing
- PSNR and SSIM evaluation
- Support for pretrained models
- GPU acceleration with PyTorch

---

## 🛠 Tech Stack

- Python
- PyTorch
- NumPy
- OpenCV
- torchvision
- PIL
- Matplotlib

---

## 📂 Project Structure

```
SwinIR/
│
├── main_test_swinir.py          # Testing script
├── main_train_psnr.py           # Training script
├── models/
│   ├── network_swinir.py        # SwinIR architecture
│   ├── network_feature.py
│   └── select_network.py
│
├── utils/
│   ├── utils_image.py
│   ├── utils_logger.py
│   ├── utils_option.py
│   └── utils_model.py
│
├── model_zoo/                   # Pretrained weights
├── testsets/                    # Test images
├── options/                     # Configuration files
└── README.md
```

---

## ⚙️ Model Pipeline

```
Input Image
      │
      ▼
Shallow Feature Extraction
      │
      ▼
Deep Feature Extraction
(Residual Swin Transformer Blocks)
      │
      ▼
Image Reconstruction
      │
      ▼
High Resolution Output
```

---

## 🧠 Architecture

The SwinIR model consists of three major stages:

1. **Shallow Feature Extraction**
   - Initial convolution layer extracts low-level features.

2. **Deep Feature Extraction**
   - Multiple Residual Swin Transformer Blocks (RSTB)
   - Window-based Multi-Head Self Attention (W-MSA)
   - Shifted Window Multi-Head Self Attention (SW-MSA)
   - Residual learning for stable training

3. **Image Reconstruction**
   - Upsampling layer
   - Final convolution layer reconstructs the high-resolution image.

---



## 📷 Example

Low Resolution Image

↓

SwinIR Network

↓

High Resolution Image

---

## ▶️ Running the Project

Clone the repository

```bash
git clone https://github.com/swarajholmukhe/swinIR.git
cd swinIR
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run inference

```bash
python main_test_swinir.py
```

Train the model

```bash
python main_train_psnr.py
```

---





---

## 📜 License

This repository is intended for educational and research purposes. Please refer to the original SwinIR repository for the official license information.
