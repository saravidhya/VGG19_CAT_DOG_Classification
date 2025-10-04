# 🐶🐱 Cat and Dog Image Classification using Transfer Learning (PyTorch)

This project demonstrates how to classify images of **cats and dogs** using **transfer learning** in PyTorch.  
We’ll use a pre-trained CNN model (like ResNet or VGG) and fine-tune it for our dataset.

---

## 📘 Overview
The model is trained on a dataset of labeled images (cats and dogs).  
Transfer learning allows us to use the power of pre-trained models trained on ImageNet to achieve high accuracy even with smaller datasets.

---

## ⚙️ Setup Instructions

### 1. Clone or Upload the Project
Upload this notebook and files to **Google Colab** or clone the project:
```bash
git clone https://github.com/yourusername/cat-dog-transfer-learning.git
cd cat-dog-transfer-learning
```

### 2. Install Dependencies
Install all required libraries using the `requirements.txt` file:
```bash
!pip install -r requirements.txt
```

---

## 📂 Dataset

Download the **Cats and Dogs dataset** from Kaggle:

**Dataset Link:** [Dogs vs Cats Dataset (Kaggle)](https://www.kaggle.com/c/dogs-vs-cats/data)

### Using Kaggle API in Colab:
1. Go to your Kaggle account → Settings → Create API Token.  
   This will download a file called `kaggle.json`.
2. Upload it to your Colab environment:
   ```python
   from google.colab import files
   files.upload()  # Upload kaggle.json
   ```
3. Move it to the correct directory and set permissions:
   ```bash
   !mkdir -p ~/.kaggle
   !mv kaggle.json ~/.kaggle/
   !chmod 600 ~/.kaggle/kaggle.json
   ```
4. Download the dataset:
   ```bash
   !kaggle competitions download -c dogs-vs-cats
   ```
5. Unzip the dataset:
   ```bash
   !unzip dogs-vs-cats.zip -d dataset/
   ```

---

## ⚡ CUDA / GPU Setup

Check for GPU availability in your Colab environment:
```python
import torch
print("CUDA available:", torch.cuda.is_available())
print("Device:", torch.device("cuda" if torch.cuda.is_available() else "cpu"))
```

If `CUDA available: True`, training will run on GPU for faster performance.

---

## 🚀 Model Training Steps
1. Load and preprocess the dataset using `torchvision.datasets.ImageFolder`
2. Apply transfer learning using **ResNet18** or **VGG16**
3. Train and validate the model
4. Evaluate the accuracy on test images

---

## 📊 Evaluation
The model outputs predictions for cats and dogs with confidence scores.  
You can visualize training loss and accuracy using Matplotlib.

---

## 🧠 Technologies Used
- PyTorch
- Torchvision
- Matplotlib
- Scikit-learn
- Kaggle API
- Google Colab

---

## 🏁 Next Steps
- Extend the project for **Cats, Dogs, and Pandas**
- Experiment with different architectures like **EfficientNet** or **MobileNet**
- Add a **Streamlit web app** for image upload and prediction

---

**Author:** Vidhiya Lakshmi  
**Dataset:** [Kaggle - Dogs vs Cats](https://www.kaggle.com/c/dogs-vs-cats/data)
