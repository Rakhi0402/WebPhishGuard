# 🛡️ Hybrid Multimodal Web Phishing Detection

A deep learning-based phishing website detection system that combines **website screenshots**, **URL text**, and **handcrafted URL features** into a single multimodal neural network. The model leverages **EfficientNet-B0**, **DistilBERT**, and engineered URL features to accurately classify websites as **Legitimate** or **Phishing**.

---

## 📌 Overview

Traditional phishing detection methods rely only on URL analysis or webpage appearance. This project improves detection accuracy by fusing information from three different modalities:

- 📷 Visual appearance of the webpage
- 🔗 URL semantic information
- 📊 Handcrafted URL-based features

The hybrid architecture captures both visual and textual cues, making it more robust against sophisticated phishing attacks.

---

## ✨ Features

- Multimodal phishing detection
- URL semantic analysis using DistilBERT
- Website screenshot analysis using EfficientNet-B0
- Handcrafted URL feature extraction
- Domain-wise train/validation/test split to avoid data leakage
- PyTorch implementation
- Performance evaluation using multiple metrics
- Confusion Matrix and Classification Report

---

## 🏗️ Model Architecture

The model consists of three parallel branches.

### 1. Image Branch
- EfficientNet-B0 (Pretrained)
- Extracts visual features from website screenshots
- Outputs a 1280-dimensional feature vector

### 2. URL Text Branch
- DistilBERT
- Tokenizes and encodes the website URL
- Produces contextual embeddings

### 3. URL Feature Branch

Extracted handcrafted features include:

- URL length
- Number of dots
- Number of slashes
- HTTPS availability
- Number of digits
- Number of special characters
- Hyphen count
- Underscore count
- Presence of IP address
- Suspicious keywords
- and other lexical characteristics

These numerical features are standardized before being fed into the network.

---

## 🔀 Feature Fusion

The outputs from all three branches are concatenated and passed through fully connected layers for final binary classification.

```
Website Screenshot
        │
 EfficientNet-B0
        │
        ├──────────────┐
                       │
URL ──► DistilBERT     │
                       │
URL Features ──────────┤
                       ▼
             Feature Concatenation
                       │
             Fully Connected Layers
                       │
               Phishing / Legitimate
```

---

## 📂 Dataset Structure

```
dataset/
│
├── urls/
│   ├── Phishing.xlsx
│   └── Legitimate.xlsx
│
└── images/
    ├── PHISHING/
    │      1.png
    │      2.png
    │      ...
    │
    └── LEGITIMATE/
           1.png
           2.png
           ...
```

Each URL corresponds to its webpage screenshot.

---

## ⚙️ Technologies Used

- Python
- PyTorch
- Transformers (HuggingFace)
- torchvision
- EfficientNet-B0
- DistilBERT
- NumPy
- Pandas
- Scikit-learn
- PIL
- Matplotlib
- tqdm

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Hybrid-Web-Phishing-Detection.git
cd Hybrid-Web-Phishing-Detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Update the dataset paths inside the notebook:

```python
urls_path = "path/to/urls"
images_path = "path/to/images"
```

Run the notebook:

```
Hybrid Fusion WebPhishng model.ipynb
```

The notebook performs:

1. Data loading
2. Feature extraction
3. Dataset preparation
4. Model creation
5. Training
6. Validation
7. Testing
8. Performance evaluation

---

## 📊 Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report

---

## 📁 Project Structure

```
Hybrid-Web-Phishing-Detection/
│
├── Hybrid Fusion WebPhishng model.ipynb
├── README.md
├── requirements.txt
├── dataset/
│   ├── urls/
│   └── images/
└── results/
```

---

## 🔬 Methodology

1. Load phishing and legitimate URLs.
2. Map each URL to its corresponding screenshot.
3. Extract handcrafted URL features.
4. Tokenize URLs using DistilBERT.
5. Process webpage screenshots using EfficientNet-B0.
6. Combine visual, textual, and numerical features.
7. Train the multimodal neural network.
8. Evaluate performance on an unseen test set.

---

## 🚀 Future Improvements

- Vision Transformer (ViT) instead of EfficientNet
- BERT/DeBERTa for richer URL embeddings
- Attention-based feature fusion
- Real-time browser extension
- Explainable AI (Grad-CAM/SHAP)
- Support for multilingual phishing websites
- Larger benchmark datasets

---

## 📚 References

- DistilBERT
- EfficientNet
- PyTorch
- HuggingFace Transformers
- Scikit-learn

---

## 👨‍💻 Author

**Rakhi Kumari**

B.Tech | Artificial Intelligence & Machine Learning Enthusiast

---

## ⭐ Acknowledgements

This project utilizes open-source libraries including:

- PyTorch
- HuggingFace Transformers
- torchvision
- Scikit-learn
- NumPy
- Pandas

Special thanks to the open-source community for providing powerful deep learning frameworks and pretrained models.

---

## 📄 License

This project is intended for educational and research purposes. Feel free to fork, modify, and build upon this work with appropriate attribution.
