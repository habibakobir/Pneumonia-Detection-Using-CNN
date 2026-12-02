# Pneumonia Detection from Chest X-ray Using CNN 

## Project Overview
This project focuses on detecting pneumonia from chest X-ray images using Deep Learning and Convolutional Neural Networks (CNN).

The system classifies chest X-ray images into two categories:
- NORMAL
- PNEUMONIA

## Project Objectives
- Collect and prepare chest X-ray images.
- Develop a custom CNN model.
- Implement pre-trained deep learning models.
- Compare model performance.
- Identify the best-performing model.

## Dataset
- Dataset Name: Chest X-Ray Images (Pneumonia)
- Total Images: 5,856
- Classes: NORMAL and PNEUMONIA
- Training Images: 5,232
- Testing Images: 624
- Training/Validation Split: 80% / 20%

Dataset Link:
https://data.mendeley.com/datasets/rscbjbr9sj/2

## Models Implemented
We implemented eight deep learning models:

1. Custom CNN
2. ResNet50
3. MobileNetV2
4. EfficientNetB0
5. DenseNet121
6. InceptionV3
7. ConvNeXt-Tiny
8. VGG16

## Training Configuration
- Optimizer: Adam
- Loss Function: Binary Cross-Entropy
- Batch Size: 16
- Epochs: 5
- Input Image Size: 150×150 and 224×224 (depending on model)

## Results
ResNet50 achieved the highest test accuracy of **84.46%**.

MobileNetV2 achieved the second-highest test accuracy of 83.17%.

## Project Structure

- Project_proposal: Project proposal PDF
- Dataset: Dataset information and download link
- Source_Code: Python notebook and source code
- Presentation: Project presentation PPT
- Research_Paper: LaTeX research paper ZIP

## Technologies Used
- Python
- TensorFlow
- Keras
- CNN
- Transfer Learning
- Google Colab

## Project Members
1. Murshada Khanom Nuri
2. Habiba Kobir

Department of Computer Science and Engineering  
North East University Bangladesh

## Conclusion
This project demonstrates the potential of deep learning in detecting pneumonia from chest X-ray images.

**Note:** This is an academic project and is not a replacement for professional medical diagnosis.
