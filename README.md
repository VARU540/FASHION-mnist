# 👕 Fashion MNIST Image Classification using Deep Learning

## 📌 Project Overview

This project focuses on image classification using the Fashion-MNIST dataset. A Convolutional Neural Network (CNN) model is trained to classify grayscale images of fashion products into one of ten categories such as T-shirts, Dresses, Shoes, Bags, and Coats.

Fashion-MNIST contains 60,000 training images and 10,000 testing images of size 28×28 pixels across 10 clothing categories, making it a popular benchmark dataset for computer vision and deep learning applications.

---

## 🎯 Objectives

* Perform image preprocessing and normalization
* Visualize Fashion-MNIST dataset samples
* Build and train a CNN model
* Evaluate model performance using accuracy and loss metrics
* Generate predictions on unseen images
* Understand deep learning concepts for image classification

---

## 🗂 Dataset Information

| Property        | Value          |
| --------------- | -------------- |
| Dataset         | Fashion-MNIST  |
| Training Images | 60,000         |
| Testing Images  | 10,000         |
| Image Size      | 28 × 28 Pixels |
| Channels        | Grayscale      |
| Classes         | 10             |

### Class Labels

| Label | Category    |
| ----- | ----------- |
| 0     | T-shirt/Top |
| 1     | Trouser     |
| 2     | Pullover    |
| 3     | Dress       |
| 4     | Coat        |
| 5     | Sandal      |
| 6     | Shirt       |
| 7     | Sneaker     |
| 8     | Bag         |
| 9     | Ankle Boot  |

Dataset details are based on the official Fashion-MNIST benchmark dataset.

---

## 🏗 Project Workflow

1. Data Loading
2. Data Exploration & Visualization
3. Data Preprocessing
4. CNN Model Development
5. Model Training
6. Model Evaluation
7. Prediction & Testing
8. Performance Analysis

---

## 🤖 Model Architecture

Input Layer (28×28×1)

⬇

Convolution Layer + ReLU

⬇

Max Pooling Layer

⬇

Convolution Layer + ReLU

⬇

Max Pooling Layer

⬇

Flatten Layer

⬇

Dense Layer

⬇

Output Layer (10 Classes)

---

## 📊 Evaluation Metrics

* Accuracy Score
* Loss Function
* Training Accuracy
* Validation Accuracy
* Confusion Matrix
* Classification Report

---

## 🛠 Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* TensorFlow
* Keras
* Jupyter Notebook

---

## 📁 Repository Structure

```text
FASHION-mnist/
│
├── model_training_notebook/
│   └── Fashion_MNIST_model_training.ipynb
│
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

```bash
git clone https://github.com/VARU540/FASHION-mnist.git

cd FASHION-mnist

pip install -r requirements.txt

jupyter notebook
```

Open:

```text
model_training_notebook/Fashion_MNIST_model_training.ipynb
```

and run all cells.

---

## 📈 Expected Results

* High classification accuracy on Fashion-MNIST dataset
* Successful identification of fashion categories
* Understanding of CNN-based image classification
* End-to-end deep learning workflow implementation

---

## 🔮 Future Improvements

* Transfer Learning using VGG16 / ResNet50
* Hyperparameter Optimization
* Model Deployment using Flask
* Real-time Fashion Image Prediction
* Explainable AI using Grad-CAM

---

## 👨‍💻 Author

**Varun Chaudhari**

Final Year Computer Engineering Student

Passionate about Artificial Intelligence, Machine Learning, Deep Learning, and Data Science.

---

## ⭐ If you found this project useful

Give this repository a star and share it with others.
git push