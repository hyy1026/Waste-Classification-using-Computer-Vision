
Overview
This project presents a computer vision-based system for classifying recyclable waste into four categories: cardboard, glass, metal, and plastic. The system leverages deep learning and transfer learning techniques to improve classification accuracy and support intelligent waste management.

Objectives

* Automate waste classification using image-based recognition
* Improve recycling efficiency and reduce contamination
* Evaluate model performance under different dataset conditions

Models Used

* ResNet18
* MobileNetV2
* EfficientNetB0

Technologies & Tools

* Python
* TensorFlow / Keras
* PyTorch
* OpenCV
* Scikit-learn
* Google Colab (GPU)

Methodology

1. Data Collection

* Public dataset (Kaggle)
* Self-collected dataset

2. Preprocessing

* CLAHE (contrast enhancement)
* Gaussian denoising
* Image sharpening

3. Training & Evaluation

* Train/validation/test split
* Metrics: Accuracy, Precision, Recall, F1-score
* Confusion matrix

Results

* EfficientNetB0 achieved the best performance
* Accuracy: approximately 91% on mixed dataset
* Strong generalization with diverse data

Key Features

* End-to-end classification pipeline
* Multi-model comparison
* Image preprocessing pipeline
* Real-world dataset integration

Applications

* Smart recycling bins
* Automated waste sorting systems
* Smart city waste management

Limitations

* Limited real-world variability
* Small self-collected dataset

Future Work

* Expand dataset diversity
* Apply advanced data augmentation
* Optimize for mobile and edge deployment


如果你之后要上传 GitHub，建议还是用 `.md`（README.md 比较好看）
如果你需要，我可以帮你做一个**更高级（带图 + badge + 排版漂亮）的版本🔥**
