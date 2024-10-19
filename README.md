#  Image Geolocation Prediction Model

**Devansh Kantesaria (2022112003)**  
*IIIT Hyderabad*

---

##  Project Overview

This project is a unified suite of three deep learning models designed to extract high-level geographic information from images. Each component solves a distinct task related to geospatial understanding:

1. **Angle Prediction (Direction)** – Predicts orientation angles from images.
2. **Coordinate Regression (LatLong)** – Predicts precise latitude and longitude.
3. **Region Classification (RegionID)** – Classifies images into predefined geographic regions.

All models utilize **state-of-the-art transformer architectures**, robust training strategies, and efficient preprocessing pipelines. These solutions are suitable for applications such as geographic localization, navigation, mapping, and Earth observation systems.

 [Project Folder (Shared Link)](https://iiithydresearch-my.sharepoint.com/:f:/g/personal/devansh_kantesaria_research_iiit_ac_in/EouX1lkzaw5Ig8twZ-wT2RoBDNjHeWpJM30Cm540p0mN7g?e=j0ToNx)

---

##  Project Components

### 1.  Direction – Angle Prediction Model

#### Task
Predict the orientation (angle) of the scene in the image, represented on the unit circle.

#### Highlights
- **Architecture**: DINOv2 ViT-B/14 Vision Transformer with custom regression head
- **Angle Representation**: Uses `(cosθ, sinθ)` format to ensure smooth angle continuity
- **Training Tricks**:
  - Mixed precision via AMP
  - Cosine LR scheduler
  - Dropout & stochastic depth for regularization
  - Gradient accumulation to simulate large batch sizes
- **Augmentations**: RandAugment, random resized crop, color jitter

#### Metric
- **Mean Absolute Error (MAE)** in degrees

---

### 2.  LatLong – Geographic Coordinate Regression

#### Task
Predict latitude and longitude from image content.

#### Highlights
- **Architecture**: DINOv2 ViT-B/14 + custom MLP regression head
- **Output**: Normalized `(latitude, longitude)` values, denormalized at inference
- **Training Details**:
  - Coordinate normalization (μ, σ) improves learning stability
  - Two-layer MLP with ReLU + Dropout
  - Batch size: 16
- **Preprocessing**: Center-cropped 476×476px images

#### Metric
- **Mean Squared Error (MSE)** of geographic distance

---

### 3. RegionID – Geographic Region Classification

#### Task
Classify an image into one of several geographic regions.

#### Highlights
- **Architecture**: Swin Transformer (`swin_base_patch4_window7_224`) fine-tuned for classification
- **Training Techniques**:
  - Gradual unfreezing with separate learning rates
  - MixUp, CutMix, RandAugment, and multi-scale crops
  - Dynamic hard sample mining
- **Optimization**:
  - Loss: Focal Loss
  - Optimizer: RAdam + Lookahead
  - Scheduler: OneCycleLR
  - Regularization: Early stopping, weight decay, gradient clipping

#### Metric
- **Classification Accuracy** and class-specific performance metrics

---

##  Tools & Libraries

- PyTorch, TorchVision
- Hugging Face Transformers (DINOv2)
- Timm (Swin Transformer)
- Albumentations, RandAugment, CutMix, MixUp
- NumPy, Pandas, Matplotlib

---

##  Dataset & Resources

The dataset used across all three tasks consists of geotagged images with annotations for angle, GPS coordinates, and region labels.

 **Access Full Dataset & Weights**:  
🔗 [Project Folder – SharePoint Link](https://iiithydresearch-my.sharepoint.com/:f:/g/personal/devansh_kantesaria_research_iiit_ac_in/EouX1lkzaw5Ig8twZ-wT2RoBDNjHeWpJM30Cm540p0mN7g?e=j0ToNx)

---

## Applications

- Geographic orientation and navigation systems
- Visual geo-localization
- Region tagging in satellite or drone imagery
- Robotics and autonomous systems
- Environmental monitoring and mapping

---

##  Future Work

- Expand support to more diverse image domains (satellite, street view, etc.)
- Ensemble predictions across tasks for multi-modal geospatial inference
- Deploy as an end-to-end geographic image understanding pipeline

---
