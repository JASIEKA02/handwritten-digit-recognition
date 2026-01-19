# Handwritten Digit Recognition (MNIST)

## 1. Description of the Real-World Problem
[cite_start]**Goal:** The intended outcome is to build a machine learning model capable of correctly classifying handwritten digits (0-9) from image data[cite: 5].

**Motivation:** Handwritten digit recognition is a foundational problem in computer vision. Solving this allows for real-world applications such as:
* Automated sorting of postal mail by zip code.
* Digitizing paper documents and bank checks.
* [cite_start]Simplifying data entry processes[cite: 6].

**Input Data:** The system measures grayscale pixel intensity values from 28x28 images. [cite_start]Each image contains a single handwritten digit[cite: 7].

[cite_start]**AI Domain:** Computer Vision / Classification[cite: 8].

---

## 2. State of the Art
[cite_start]Here are three standard approaches to solving this problem[cite: 9, 10]:

### A. Support Vector Machines (SVM)
* **Description:** A classic machine learning algorithm that finds a hyperplane to separate classes.
* **Strengths:** Works well on smaller datasets; mathematically robust.
* [cite_start]**Weaknesses:** Computationally expensive on large datasets; does not capture spatial hierarchies in images as well as Deep Learning[cite: 11].

### B. LeNet-5 (Early CNN)
* **Description:** One of the very first Convolutional Neural Networks designed specifically for handwritten digits.
* **Strengths:** Introduced the concept of convolutions for image features; highly effective for simple images like MNIST.
* **Weaknesses:** Too simple for modern, complex color images (like ImageNet).

### C. Vision Transformers (ViT)
* **Description:** A modern approach that treats image patches like words in a sentence, using self-attention mechanisms.
* **Strengths:** State-of-the-art performance on massive datasets; captures global context better than CNNs.
* **Weaknesses:** Requires massive amounts of data to train from scratch; overkill for simple tasks like MNIST.

---

## 3. Chosen Concept & Solution
**Method:** We applied a **Convolutional Neural Network (CNN)**. [cite_start]This method scans the image using filters to detect features (edges, curves) and builds a hierarchy of patterns to identify the digit[cite: 17].

**Data Required:** The MNIST dataset (Public & Easy), consisting of 70,000 grayscale images (60,000 training, 10,000 testing). [cite_start]The data is built into TensorFlow/Keras[cite: 15].

**Algorithm Output:** A probability distribution across 10 classes (digits 0-9). [cite_start]The class with the highest probability is the predicted digit[cite: 16].

**Real-World Implementation Requirements:** To deploy this, one would need:
* A camera or scanner to capture the input.
* A preprocessing pipeline to resize/grayscale the input to match the training format (28x28).
* [cite_start]A Python backend (e.g., Flask/FastAPI) to run the inference[cite: 18].

---

## 4. Results & Testing
[cite_start]**Testing Procedure:** The model was evaluated on a held-out test set of 10,000 images that the model had never seen during training[cite: 19].

**Performance:**
* **Baseline (MLP):** ~97.7% Accuracy
* **Final Model (CNN):** ~98.8% Accuracy

**Challenges:**
* Misclassifications occurred mostly between digits that look similar (e.g., distinguishing a messy "4" from a "9").
