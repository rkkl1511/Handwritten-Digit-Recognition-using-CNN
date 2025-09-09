Handwritten Digit Recognition using CNN

This project implements a Convolutional Neural Network (CNN) to classify handwritten digits (0–9) from the MNIST dataset. The model learns features automatically from raw pixel values of 28×28 grayscale images and achieves high accuracy in digit prediction.

📌 Project Overview

Dataset: MNIST (60,000 training + 10,000 testing images)

Input: 28×28 grayscale images

Output: Digit class (0–9)

Accuracy: ~99% on test data

🏗️ Model Architecture

Conv2D + ReLU – feature extraction

MaxPooling2D – dimensionality reduction

Conv2D + ReLU + MaxPooling – deeper feature learning

Flatten Layer – converts 2D maps into 1D vector

Dense Layer (ReLU) – fully connected layer

Dense Layer (Softmax) – output probabilities for 10 classes

⚙️ Requirements

Install the dependencies using:

pip install -r requirements.txt


requirements.txt may include:

Python 3.x

TensorFlow / Keras

NumPy

Matplotlib

🚀 How to Run

Clone the repository and run the training script:

git clone https://github.com/your-username/handwritten-digit-cnn.git
cd handwritten-digit-cnn
python train.py

📊 Results

The trained CNN achieves ~99% accuracy on the MNIST test dataset, proving its effectiveness in recognizing handwritten digits.

📌 Applications

Digit recognition systems (e.g., postal codes, bank checks)

Learning foundation for computer vision tasks

Extension into object detection, handwriting analysis, and OCR
