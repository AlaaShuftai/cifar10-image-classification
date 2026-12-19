# CIFAR-10 Image Classification

A computer vision project exploring multi-class image classification through deep learning and classical machine learning. The project compares different approaches to representing and learning from image data using the CIFAR-10 benchmark dataset.

**Contributor:** Alaa Eshfaq Shuftai  
**Project type:** Collaborative academic project  
**Domain:** Computer Vision · Deep Learning · Machine Learning

## My Role & Contributions

As a member of the project team, I contributed across the image classification workflow, from data preparation to model development, evaluation, and technical documentation.

- **Dataset exploration and preprocessing:** Examined image classes, visualized representative samples, normalized pixel values, and adapted input shapes to different model requirements.
- **CNN development:** Contributed to designing and implementing a convolutional neural network using convolution, max pooling, and dense layers for spatial feature learning.
- **RNN development:** Implemented recurrent layers and transformed images into row-based sequences to explore an alternative representation of visual data.
- **Classical machine learning:** Contributed to implementing a Decision Tree classifier using flattened image features as a baseline.
- **Training and experimentation:** Participated in model training and experiments with network depth and training epochs, as documented in the project report.
- **Model evaluation and visualization:** Analyzed accuracy and loss curves, compared classification approaches, and visualized image samples and training behavior.
- **Research and technical documentation:** Contributed to documenting the methodology, architectural choices, experimental observations, and potential improvements.

## Project Objective

Explore how different model architectures process visual information and address the challenges of classifying low-resolution RGB images with variations in object appearance, orientation, lighting, and background.

## Dataset

[CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) is a publicly available benchmark dataset containing 60,000 RGB images of size 32 × 32 pixels, with 50,000 training images and 10,000 test images.

The ten classes are airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck. The dataset is loaded directly through Keras.

## Technical Workflow

1. Load the dataset and inspect representative images from each class.
2. Normalize pixel values for neural networks and prepare model-specific input representations.
3. Implement and train CNN and RNN architectures.
4. Train a Decision Tree baseline on flattened pixel features.
5. Evaluate the models and visualize neural network training histories.
6. Compare the modeling approaches and document technical limitations.

## Model Architectures

| Model | Implementation | Input representation |
| --- | --- | --- |
| CNN | Three convolutional layers, max pooling, flattening, dense layers and softmax | 32 × 32 × 3 RGB images |
| RNN | Two SimpleRNN layers with 64 units each, followed by a softmax output layer | 32 time steps × 96 features |
| Decision Tree | Scikit-learn DecisionTreeClassifier | 3,072 flattened pixel features |

The neural networks use the Adam optimizer, sparse categorical cross-entropy loss, and accuracy monitoring. The saved notebook trains both networks for 10 epochs with a batch size of 64.

## Technologies

- Python
- TensorFlow / Keras — neural network development and training
- Scikit-learn — classical classification and evaluation
- NumPy — array manipulation and input reshaping
- Matplotlib — image visualization and learning curves
- Jupyter Notebook / Google Colab — experimentation

## Repository Contents

| File | Description |
| --- | --- |
| [Yet_another_copy_of_CIFAR10.ipynb](Yet_another_copy_of_CIFAR10.ipynb) | Model implementations, training, evaluation, and visualizations |
| [Image Classification Project Report.pdf](Image%20Classification%20Project%20Report.pdf) | Academic report and experimental discussion |
| README.md | Project overview and individual contributions |

## Getting Started

Open the notebook in Google Colab or Jupyter. For a local environment, install the required packages:

```bash
pip install tensorflow scikit-learn numpy matplotlib jupyter
```

Launch Jupyter:

```bash
jupyter notebook
```

Open `Yet_another_copy_of_CIFAR10.ipynb` and execute the cells in order. Internet access is required for the initial CIFAR-10 download. A GPU is optional but may accelerate neural network training.

## Limitations & Future Work

- The notebook uses the test split as validation data during neural network training. A separate validation split should be introduced to preserve an independent final test evaluation.
- The saved implementation does not include data augmentation, a confusion matrix, or a Random Forest model, although these are mentioned in the report. The README describes the implemented notebook rather than treating those items as completed work.
- Future experiments could investigate data augmentation, transfer learning, systematic hyperparameter tuning, and class-level error analysis.
- The project is an academic experiment rather than a production-ready image classification system.

## Acknowledgments

This project was developed collaboratively as an academic team project. The contributions listed above describe my individual involvement within the shared work, not sole ownership of the implementation.

Dataset credit: Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton — CIFAR-10.
