# 🪨✂️📄 Rock Paper Scissors Image Classification  

## 📌 Project Description  
This project implements **image classification** using **Convolutional Neural Network (CNN)** in a Google Colab GPU environment.  
The model is trained on the **Rock-Paper-Scissors dataset (Dicoding)** and classifies hand gesture images into 3 categories: **Rock, Paper, Scissors**.  

The main objective is to demonstrate the workflow of data preprocessing, training, and evaluation for beginner-level image classification tasks.  

## ⚙️ Technologies Used  
- **Python 3** (Google Colab Environment) – main programming language.  
- **TensorFlow 2.18 / Keras** – deep learning framework.  
- **Matplotlib** – training history visualization.  
- **NumPy & Pandas** – data processing.  
- **Google Colab** – environment for GPU acceleration.  

## 📊 Model Architecture  
- Conv2D + MaxPooling (32 → 64 → 128 → 512 filters)  
- Dropout (0.4)  
- Flatten  
- Dense (512 → 256 → 3 with Softmax)  
**Total parameters: ~13M**
  
## 🎯 Results  
- Training accuracy: **95%+**  
- Validation accuracy: **96%+**  
- Early stopping when accuracy >97%.
- 
