# Sign Language Interpreter using Deep Learning
> A sign language interpreter using live video feed from the camera. 


## Table of Contents
- [About The Project](#about-the-project)
- [Features](#features)
- [Built With](#built-with)
- [Installation](#installation)
- [Usage](#usage)

## About The Project

This project addresses the communication gap faced by individuals who are deaf or hard of hearing by creating an intuitive, real-time sign language interpreter. Using the power of deep learning and computer vision, the application captures video from a standard webcam, identifies American Sign Language (ASL) gestures, and translates them into text.

The core of the project is a Convolutional Neural Network (CNN) built with TensorFlow and Keras. This model was trained on a custom dataset of thousands of hand gesture images, enabling it to recognize signs with high accuracy. OpenCV is used to handle the live video feed, isolate the user's hand from the background through color segmentation, and preprocess the images for the model. The result is a seamless and interactive tool that demonstrates the practical application of AI in assistive technology.

---


## Features
* **Real-Time Gesture Recognition:** Translates ASL signs from a live webcam feed.
* **High Accuracy:** Achieves over 95% prediction accuracy on 44 different ASL characters.
* **Custom Gesture Training:** Includes scripts to easily train the model on new, user-defined gestures.

---

## Built With
* [Python](https://www.python.org/)
* [TensorFlow](https://www.tensorflow.org/)
* [Keras](https://keras.io/)
* [OpenCV](https://opencv.org/)

---

## Installation

To get a local copy up and running, follow these steps.

1.  **Clone the repo**
    ```sh
    git clone [https://github.com/your_username/your_repository.git](https://github.com/your_username/your_repository.git)
    cd your_repository
    ```

2.  **Create a Virtual Environment** (Recommended)
    ```sh
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install requirements**
    ```sh
    python -m pip install -r install_packages.txt
    ```

---

## Usage

There are two ways to use this project: running the pre-trained model or training your own.

### 1. Running the Pre-trained Model

This allows you to immediately use the sign language interpreter.

1.  **Calibrate for your hand:** Run this script and follow the on-screen instructions. Place your hand in the green squares and press 'c' to capture the skin tone, then 's' to save.
    ```sh
    python set_hand_histogram.py
    ```

2.  **Launch the application:**
    ```sh
    python final.py
    ```

### 2. Training the Model From Scratch

Follow these steps if you want to add new gestures and retrain the model.

1.  **Calibrate Hand Histogram:** Run `python set_hand_histogram.py` as described above.

2.  **Create New Gestures:** For each new gesture, run the script and follow the prompts to record images.
    ```sh
    python create_gestures.py
    ```

3.  **Augment Data:** This script flips all the images to double the dataset size.
    ```sh
    python Rotate_images.py
    ```

4.  **Load and Split Data:** This prepares the image data for training by splitting it into training, validation, and test sets.
    ```sh
    python load_images.py
    ```
5.  **Train the Model:** This will start the training process and save the final model as `cnn_model_keras2.h5`.
    ```sh
    python cnn_model_train.py
    ```

---
