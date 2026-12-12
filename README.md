# Diabetic Retinopathy Classification Using Bioinspired Image Processing and CNN

## Overview

Diabetic Retinopathy (DR) is a progressive eye disease caused by diabetes. It is caused by damage to the blood vessels in the retina, which can lead to blindness, especially if diabetes or other health problems are poorly managed.

Traditional diagnostic assessment consists of detection of subtle features, such as microaneurysms, exudates, intra-retinal hemorrhages and sometimes their position relative to each other on images of the eye. This manual process is time-consuming and prone to variability.

This project seeks to automate and improve the process of diagnosis to identify and classify the presences of these subtle features through using bioinspired methods for image processing and Convolutional Neural Networks (CNN) to classify retinal fungal images.

## Dataset

The project uses a large set of retina images with the training images set clinically rate from a scale of 0 to 4:

- **0 - No DR**
- **1 - Mild**
- **2 - Moderate**
- **3 - Severe**
- **4 - Proliferative DR**

## Methodology

### Image Processing

This project used several bioinspired filters for image processing.

- **Parvocellular filter:** Used to compress the luminance range and allow very bright areas and very dark ones to be visible on the same image with lots of details.
- **Laplacian of Gaussian filter:** Used for edge detection.
- **Gabor filter:** Used for edge detection.

### CNN Architecture

The diabetic retinopathy classification model was developed using **ResNet50**, a CNN pretrained on the **ImageNet** dataset.

The input images were represented as **224 × 224 × 3** arrays, where the three channels corresponded to the **Difference of Gaussian (DoG), Parvo, and Gabor-filtered images**, respectively.

A **Global Average Pooling** layer was added to reduce the spatial dimensions of the extracted feature maps. To reduce overfitting, a **Dropout layer with a rate of 0.5** was applied before the final classification layer.

The resulting model contained approximately **24.1 million parameters**.

## Training

The ResNet50-based model was trained for **30 epochs** with a **batch size of 32** using the **Adam optimizer** with a learning rate of **0.0001**.

The model used **sparse categorical cross-entropy** as the loss function and **accuracy** as the evaluation metric. During training, both training and validation loss and accuracy were monitored to assess model performance.

After 30 epochs, the model achieved:

- **Training accuracy:** approximately 87.6%
- **Validation accuracy:** approximately 79.1%
- **Training loss:** 0.325
- **Validation loss:** 0.651