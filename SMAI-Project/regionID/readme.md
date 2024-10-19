# Geographic Region Classification Model

## Project Overview
This project implements a model for classifying images into geographic regions. The solution utilizes a transformer-based architecture with advanced training techniques.

## Technical Approach
- **Model Architecture**: Pretrained Swin Transformer (swin_base_patch4_window7_224) fine-tuned for region classification
- **Transfer Learning**: Gradual unfreezing strategy with higher learning rates for classification head
- **Data Preprocessing**: Multi-scale crops, RandAugment, color augmentation, and random erasing
- **Advanced Augmentation**: MixUp and CutMix for improved generalization and regularization

## Implementation Details
- **Loss Function**: Focal Loss to handle potential class imbalance
- **Optimization**: RAdam with Lookahead optimizer for faster convergence
- **Learning Rate**: OneCycleLR schedule with separate rates for backbone and head
- **Hard Example Mining**: Dynamic sample weighting based on per-sample losses
- **Regularization**: Weight decay, gradient clipping, and early stopping

The model achieves strong region classification performance by leveraging state-of-the-art transformer architecture with customized training techniques.

link : https://iiithydresearch-my.sharepoint.com/:f:/g/personal/devansh_kantesaria_research_iiit_ac_in/EouX1lkzaw5Ig8twZ-wT2RoBDNjHeWpJM30Cm540p0mN7g?e=j0ToNx