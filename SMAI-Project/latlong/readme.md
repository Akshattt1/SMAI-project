# Geographic Coordinates Prediction Model

## Project Overview
This project implements a model for predicting precise geographic coordinates (latitude and longitude) from images. The solution leverages a transformer-based architecture to learn spatial relationships within geographic imagery.

## Technical Approach
- **Model Architecture**: Fine-tuned DINOv2 ViT-B/14 (Vision Transformer) with a custom regression head for coordinate prediction
- **Output Representation**: Direct regression of normalized latitude and longitude values, which are denormalized during inference
- **Statistical Normalization**: Geographic coordinates are normalized using mean and standard deviation to improve training stability
- **Data Preprocessing**: Images resized to 476×476px (compatible with ViT patch size) with center cropping to maintain aspect ratio

## Implementation Details
- **Transfer Learning**: Vision Transformer backbone uses weights from a pre-trained DINOv2 model, with custom trained final layers
- **Regression Head**: Two-layer MLP with intermediate ReLU activation and dropout regularization for robust predictions
- **Batch Processing**: Efficient batch prediction with 16 images per batch for faster inference
- **Evaluation**: Model performance measured using Mean Squared Error (MSE) for geographic distance accuracy
- **Output Format**: Predictions saved in structured CSV format with normalized coordinates converted back to geographic scale

The model achieves coordinate prediction with high accuracy, enabling applications in geographic image localization and mapping.

link : https://iiithydresearch-my.sharepoint.com/:f:/g/personal/devansh_kantesaria_research_iiit_ac_in/EouX1lkzaw5Ig8twZ-wT2RoBDNjHeWpJM30Cm540p0mN7g?e=j0ToNx