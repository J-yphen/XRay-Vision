# XRay-Vision
## Key Features
* **Multi-Architecture Benchmarking:** A rigorous comparison across three paradigms:
    * **Classical ML:** Texture analysis (GLCM, Wavelet) combined with SVM/Random Forest.
    * **Transfer Learning:** Fine-tuning state-of-the-art CNNs (ResNet50, DenseNet).
    * **Vision Transformers (ViT):** Leveraging self-attention for global context.
* **Feature Space Visualization:** Utilized **PCA** and **t-SNE** to project high-dimensional feature embeddings, visualizing class separability and cluster formation.
* **Explainable AI (XAI):** Integrated **Grad-CAM** to generate heatmaps for model transparency.

## Methodology

### 1. Classical Machine Learning (Feature Engineering)
We extracted handcrafted features to capture texture and frequency patterns:
* **GLCM (Gray-Level Co-occurrence Matrix):** To capture textural relationships between pixels.
* **Wavelet Transform:** To analyze frequency components at different scales.
* **Classifiers:** These features were fed into SVMs and Random Forests for baseline classification.

### 2. Deep Learning & Transfer Learning
* **Transfer Learning:** leveraged pre-trained weights from ImageNet (ResNet50, VGG16) to overcome data scarcity.
* **Vision Transformers (ViT):** Treated images as sequences of patches to model long-range dependencies.

### 3. Dimensionality Reduction
To understand how well the models separated the classes (COVID-19 vs. Pneumonia vs. Normal), we extracted features from the penultimate layer and visualized them using:
* **PCA (Principal Component Analysis):** For variance retention.
* **t-SNE (t-Distributed Stochastic Neighbor Embedding):** For visualizing local clusters.
