# Rice Variety Image Classification Using Convolutional Neural Networks

A deep learning project that uses a Convolutional Neural Network (CNN) to classify rice grain images into their corresponding varieties. The project demonstrates an end-to-end image-classification workflow, including dataset preparation, image preprocessing, data augmentation, model training, and evaluation using TensorFlow and Keras.

## Project Overview

Rice grains from different varieties can have similar visual characteristics, making automated classification a useful computer vision task. This project explores how a CNN can learn visual patterns from rice grain images and use those patterns to predict a rice variety.

The model is developed with TensorFlow/Keras using a sequential CNN architecture. The image pipeline includes preparing the dataset, organizing data splits, preprocessing images, and applying image augmentation during training. Training and validation performance can then be examined to assess how well the model learns and generalizes to unseen images.

## Dataset

The project uses the **Rice Image Dataset** by Murat Koklu and collaborators.

- **Dataset source:** [Rice Image Dataset – Kaggle](https://www.kaggle.com/datasets/muratkokludataset/rice-image-dataset)
- **Dataset information:** [Murat Koklu – Datasets](https://www.muratkoklu.com/datasets/)
- **Task:** Multi-class image classification
- **Total images:** 75,000
- **Number of classes:** 5
- **Images per class:** 15,000

### Rice Varieties

| Class | Description |
|---|---|
| Arborio | A short-grain rice variety |
| Basmati | A long-grain aromatic rice variety |
| Ipsala | A rice variety commonly cultivated in Türkiye |
| Jasmine | An aromatic long-grain rice variety |
| Karacadag | A rice variety associated with the Karacadag region |

The dataset contains images of individual rice grains. The model learns to distinguish the varieties from visual information in the images rather than from manually entered tabular measurements.

## Methodology

The project follows the image-classification workflow below. Exact image dimensions, split ratios, augmentation parameters, and training settings should follow the configuration in the notebook or training script included in the repository.

### 1. Dataset Preparation

The image dataset is organized by class so that the class directory names can be used as labels. The data is divided into training and validation subsets using a folder-splitting workflow.

### 2. Image Preprocessing

Images are prepared for CNN input. This includes resizing images to a consistent input shape and applying the pixel preprocessing required by the model.

### 3. Data Augmentation

`ImageDataGenerator` is used as part of the image pipeline to apply augmentation during training. Augmentation introduces variation in the training images and can help reduce overfitting. The actual transformations are controlled by the generator configuration in the project code.

### 4. CNN Architecture

The classifier is built using the Keras `Sequential` API. A CNN learns hierarchical visual representations through convolution and pooling operations, then uses dense layers to map the learned features to the rice-variety classes.

At a high level, the model consists of:

1. Convolutional layers to extract visual features.
2. Pooling layers to reduce spatial dimensions.
3. Flattening and dense layers for classification.
4. An output layer that produces class predictions.

### 5. Model Training

The model is trained using the prepared training images. Validation data is used to monitor model performance during training. Accuracy and loss can be examined across epochs to understand learning behavior and identify potential overfitting.

### 6. Evaluation and Prediction

The trained model is evaluated using the evaluation steps implemented in the notebook. It can also be used to predict the variety represented in an input rice-grain image, provided the image is preprocessed using the same input pipeline as the training data.

## Technology Stack

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model construction and training API |
| NumPy | Numerical operations |
| Matplotlib | Training and image visualizations |
| Pillow (PIL) | Image loading and manipulation |
| `split-folders` | Organizing image data into dataset splits |
| Google Colab / Jupyter Notebook | Development and experimentation environment |

## Project Workflow

```text
Rice Image Dataset
        |
        v
Dataset Organization
        |
        v
Image Preprocessing
        |
        v
Data Augmentation
        |
        v
Training and Validation Data
        |
        v
Sequential CNN Model
        |
        v
Model Training
        |
        v
Evaluation and Visualization
        |
        v
Rice Variety Prediction
```

## Getting Started

### Prerequisites

- Python installed, or access to Google Colab.
- The project notebook or training script from this repository.
- Access to the Rice Image Dataset.

### 1. Clone the Repository

```bash
git clone https://github.com/niisaicaa/Proyek-Klasifikasi-Gambar-Beras.git
cd Proyek-Klasifikasi-Gambar-Beras
```

### 2. Install Dependencies

If the repository includes a `requirements.txt` file, install the listed dependencies:

```bash
pip install -r requirements.txt
```

Otherwise, install the core packages used by the project:

```bash
pip install tensorflow numpy matplotlib pillow split-folders
```

### 3. Prepare the Dataset

Download the Rice Image Dataset from [Kaggle](https://www.kaggle.com/datasets/muratkokludataset/rice-image-dataset), then make sure its directory structure matches the paths expected by the notebook or training script. If the project uses Kaggle authentication, configure the Kaggle API credentials in the execution environment. Do not upload private API tokens or credentials to GitHub.

### 4. Run the Project

Open the image-classification notebook in Google Colab or Jupyter Notebook and execute its cells in order, starting from dataset setup and preprocessing through model training and evaluation.

> **Note:** The exact notebook filename and any required dataset paths should be taken from the files in this repository.

## Results

The notebook generates training and validation outputs for reviewing model performance. Add the final metrics and plots here after confirming them from a completed run of the current notebook. No accuracy value is stated in this README because the repository contents and a reproducible evaluation output could not be verified during its preparation.

Recommended items to include in this section:

- Final training and validation accuracy.
- Final training and validation loss.
- Test-set metrics, if a separate test set is implemented.
- A sample prediction showing the input image and predicted rice variety.

## Potential Improvements

- Use a dedicated, stratified test set for a final unbiased evaluation.
- Apply early stopping and model checkpointing to retain the best-performing model.
- Compare the baseline CNN with transfer-learning architectures.
- Analyze class-wise precision, recall, and F1-score in addition to accuracy.
- Export and validate deployment formats such as TensorFlow Lite or TensorFlow.js when deployment is required.

## Dataset Reference

Koklu, M., Cinar, I., & Taspinar, Y. (2021). *Classification of rice varieties with deep learning methods*. Computers and Electronics in Agriculture, 187, 106285. https://doi.org/10.1016/j.compag.2021.106285

Dataset page: [Murat Koklu – Rice Image Dataset](https://www.muratkoklu.com/datasets/)

---

This repository is an academic machine learning project demonstrating the application of deep learning and computer vision to rice variety classification.
