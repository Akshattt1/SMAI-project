# Angle Prediction Model for Geographic Orientation

## Project Overview
This project implements a model to predict angle orientations from geographic images. The solution utilizes a transformer-based architecture that leverages transfer learning from a pre-trained vision model.

## Technical Approach
- **Model Architecture**: Fine-tuned DINOv2 ViT-B/14 (Vision Transformer) with a custom regression head
- **Transfer Learning**: Patch embedding and first half of transformer blocks are frozen while later layers are fine-tuned
- **Angle Representation**: Angles are represented as (cos, sin) coordinates on the unit circle, ensuring continuity at 0/360 degrees
- **Data Preprocessing**: Images resized to 476×476px (multiple of patch size), with advanced augmentations including:
  - Random resized crops
  - RandAugment for automated augmentation policy
  - Color jittering for robustness to lighting variations

## Training Innovations
- **Mixed Precision Training**: Uses PyTorch AMP for faster training
- **Regularization**: Employs dropout and stochastic depth in transformer blocks
- **Optimization**: AdamW with separate learning rates (5× higher for new layers)
- **Gradient Accumulation**: Simulates larger batch sizes on memory-constrained hardware
- **LR Scheduling**: Cosine annealing schedule to stabilize training

The model achieves strong performance with a Mean Absolute Error (MAE) metric measured in degrees.

link https://iiithydresearch-my.sharepoint.com/:f:/g/personal/devansh_kantesaria_research_iiit_ac_in/EouX1lkzaw5Ig8twZ-wT2RoBDNjHeWpJM30Cm540p0mN7g?e=j0ToNx