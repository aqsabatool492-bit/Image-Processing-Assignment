# Image Processing and Convolutional Neural Network (CNN) Experiments

## Overview

This project demonstrates fundamental and advanced image processing techniques using Python, OpenCV, NumPy, Matplotlib, TensorFlow, and Keras.

The project explores digital image processing, handwritten digit and letter recognition, conventional image patching, and Convolutional Neural Network (CNN) architectures.

The assignment is organized into four main parts:

1. **Non-MNIST Image Processing:** Processing ordinary digital images using image enhancement, filtering, transformations, and Optical Character Recognition (OCR).
2. **MNIST Image Processing:** Exploring handwritten digit images and applying various image processing operations.
3. **Conventional Image Patching:** Dividing ordinary digital images into smaller equal-sized patches, including 4 patches (2 × 2) and 16 patches (4 × 4).
4. **CNN Experiments:** Building and training CNN models for handwritten digit and letter recognition, and experimenting with advanced CNN techniques such as layer freezing, unfreezing, and adding convolutional layers.

The objective is to develop practical understanding of image representation, processing, enhancement, feature extraction, image classification, and deep learning.

---

## Project Structure

```text
Image_Processing_Project/
│
├── README.md
│
├── Non-MNIST/
│   └── Image_Processing.ipynb
│
├── MNIST/
│   └── MNIST_Processing.ipynb
│
├── Image_Patching/
│   └── ImagePatching.py
│
└── CNN_Experiments/
    │
    ├── 01_MNIST_CNN.ipynb
    ├── MNIST_CNN_Model.keras
    │
    ├── 02_EMNIST_Letters_CNN.ipynb
    ├── EMNIST_Letters_CNN.keras
    │
    ├── 03_CNN_Layer_Freezing.ipynb
    └── Best_CNN_Model.keras
```

---

# Part 1: Non-MNIST Image Processing

**Notebook:** `Image_Processing.ipynb`

This part focuses on processing ordinary digital images instead of a predefined handwritten digit dataset.

### 1. Image Loading

- Loaded images using OpenCV.
- Read images from the project directory.
- Displayed image dimensions and pixel matrices.
- Understood image representation using height, width, and color channels.

### 2. Image Display

- Displayed original images using Matplotlib.
- Converted images from BGR to RGB color format for correct visualization.

### 3. Grayscale Conversion

- Converted color images into grayscale.
- Understood RGB/BGR image representation using three channels.
- Observed differences between color and grayscale images.

### 4. Gaussian Blurring

- Applied Gaussian Blur using OpenCV.
- Experimented with different kernel sizes.
- Observed how blurring smooths images and reduces fine details.

### 5. Noise Removal

- Applied Non-Local Means Denoising.
- Reduced unwanted noise in grayscale images.
- Compared denoising results using different strength values.

### 6. Salt-and-Pepper Noise

- Added artificial white and black pixels to images.
- Observed how random noise affects image quality.

### 7. Image Sharpening

- Used a sharpening kernel with OpenCV's `filter2D()`.
- Enhanced edges and image details.

### 8. Brightness and Darkness Adjustment

- Increased image brightness.
- Decreased image brightness.
- Used `convertScaleAbs()` to adjust pixel intensities.

### 9. Image Cropping

- Extracted selected regions from original images.
- Used NumPy array slicing to crop images.

### 10. Image Resizing

- Changed image dimensions.
- Generated smaller and larger versions of original images.

### 11. Optical Character Recognition (OCR)

- Used the Pytesseract library.
- Configured the Tesseract OCR engine.
- Extracted text from images containing readable text.
- Applied grayscale conversion and thresholding to improve text recognition.

### 12. Image Thresholding

- Converted grayscale images into binary images.
- Applied OpenCV thresholding techniques.
- Separated foreground text from the background.

---

# Part 2: MNIST Image Processing

**Notebook:** `MNIST_Processing.ipynb`

This part uses the MNIST dataset, which contains handwritten digit images representing numbers from 0 to 9.

### 1. Library Importation

Imported the required Python libraries:

- NumPy
- Matplotlib
- OpenCV
- Scikit-learn

### 2. Dataset Loading

- Loaded the MNIST dataset using Scikit-learn's `fetch_openml()`.
- Used the `mnist_784` dataset.
- Downloaded and stored the dataset in the project's dataset directory.

### 3. Dataset Exploration

Examined the dataset and displayed:

- Total number of images.
- Number of pixels per image.
- Shape of the labels.
- First ten handwritten digit labels.

### 4. Image Matrix and Reshaping

- Selected individual MNIST images.
- Examined their pixel matrices.
- Reshaped images from 784 pixel values into 28 × 28 matrices.

### 5. Image Visualization

- Displayed individual handwritten digit images.
- Visualized the first ten MNIST digits.
- Displayed their corresponding labels using Matplotlib.

### 6. Noise Removal

- Applied median filtering using OpenCV.
- Reduced unwanted noise in images.

### 7. Gaussian Blurring

- Applied Gaussian Blur.
- Smoothed handwritten digit images.

### 8. Image Sharpening

- Created a sharpening kernel.
- Enhanced edges and details of handwritten digits.

### 9. Binary Thresholding

- Applied binary thresholding.
- Converted grayscale digit images into black-and-white images.

### 10. Salt-and-Pepper Noise

- Added artificial white and black pixels.
- Observed the effects of noise on handwritten digits.

### 11. Noise Removal from Noisy Images

- Applied median filtering to noisy images.
- Compared noisy and denoised results.

### 12. Brightness and Darkness Adjustment

- Increased the brightness of handwritten digits.
- Decreased image brightness.
- Observed changes in pixel intensity.

### 13. Image Resizing

- Increased image dimensions from 28 × 28 to 56 × 56.
- Used nearest-neighbor interpolation.

### 14. Image Cropping

- Extracted central regions of handwritten digits.
- Demonstrated image cropping using array slicing.

---

# Part 3: Conventional Image Patching

**Python File:** `ImagePatching.py`

This part demonstrates image patching using ordinary digital images rather than the MNIST dataset.

Image patching is the process of dividing a larger image into smaller rectangular regions called **patches**.

### 1. Image Loading

- Loaded conventional digital images using OpenCV.
- Displayed original images.
- Examined image dimensions and pixel representation.

### 2. Image Preparation

- Retrieved image height and width.
- Adjusted image dimensions to ensure equal-sized patches.
- Prepared images for division into smaller regions.

### 3. Dividing an Image into 4 Patches

- Divided the original image into 4 equal-sized patches.
- Used a 2 × 2 grid (2 rows and 2 columns).
- Extracted and displayed each patch separately.
- Examined the dimensions of individual patches.

### 4. Dividing an Image into 16 Patches

- Divided the same original image into 16 equal-sized patches.
- Used a 4 × 4 grid (4 rows and 4 columns).
- Extracted and displayed all 16 patches.
- Examined the dimensions of individual patches.

### 5. Patch Visualization

- Displayed the original image and its 4 patches.
- Visualized all 16 patches using Matplotlib.
- Compared how the original image is divided into smaller regions.

### Image Patching Summary

| Division | Rows | Columns | Total Patches |
|---|---:|---:|---:|
| 2 × 2 | 2 | 2 | 4 |
| 4 × 4 | 4 | 4 | 16 |

Image patching helps in understanding local image regions and is commonly used in computer vision, image analysis, and machine learning applications.

---

# Part 4: Convolutional Neural Network (CNN) Experiments

**Folder:** `CNN_Experiments/`

This part explores Convolutional Neural Networks (CNNs) for handwritten digit and letter recognition, along with advanced CNN architecture experiments.

CNNs are deep learning models commonly used in image classification and computer vision. They automatically learn image features through convolutional and pooling operations.

## Model 1: MNIST Handwritten Digit Recognition

**Notebook:** `01_MNIST_CNN.ipynb`

**Saved Model:** `MNIST_CNN_Model.keras`

### Objective

Develop a CNN model to recognize handwritten digits from 0 to 9 using the MNIST dataset.

### Dataset Information

| Feature | Details |
|---|---|
| Dataset | MNIST |
| Training Images | 60,000 |
| Testing Images | 10,000 |
| Image Dimensions | 28 × 28 |
| Image Channels | 1 (Grayscale) |
| Number of Classes | 10 |
| Classes | 0–9 |

### Implementation

1. Imported TensorFlow, Keras, NumPy, and Matplotlib.
2. Loaded the MNIST dataset using Keras.
3. Visualized sample handwritten digit images.
4. Normalized pixel values between 0 and 1.
5. Reshaped images to include the grayscale channel dimension.
6. Built a CNN architecture using:
   - Convolutional layers.
   - Max-pooling layers.
   - Flatten layer.
   - Fully connected Dense layers.
7. Compiled the model using the Adam optimizer and sparse categorical cross-entropy loss.
8. Trained the model for 5 epochs.
9. Evaluated the model using testing data.
10. Visualized training and validation accuracy and loss.
11. Generated predictions for handwritten digits.
12. Created a confusion matrix and classification report.

### CNN Architecture

| Layer | Configuration |
|---|---|
| Input | 28 × 28 × 1 |
| Conv2D | 32 filters, 3 × 3 |
| MaxPooling2D | 2 × 2 |
| Conv2D | 64 filters, 3 × 3 |
| MaxPooling2D | 2 × 2 |
| Flatten | Feature conversion |
| Dense | 64 neurons |
| Output | 10 neurons, Softmax |

### Results

- Training Accuracy: 99.31%
- Validation Accuracy: 98.95%
- Test Accuracy: **98.98%**

---

## Model 2: EMNIST Handwritten Letter Recognition

**Notebook:** `02_EMNIST_Letters_CNN.ipynb`

**Saved Model:** `EMNIST_Letters_CNN.keras`

### Objective

Develop a CNN model to recognize handwritten English alphabet letters from A to Z using the EMNIST Letters dataset.

### Dataset Information

| Feature | Details |
|---|---|
| Dataset | EMNIST Letters |
| Training Images | 88,800 |
| Testing Images | 14,800 |
| Image Dimensions | 28 × 28 |
| Image Channels | 1 (Grayscale) |
| Number of Classes | 26 |
| Classes | A–Z |

### Implementation

1. Imported TensorFlow, TensorFlow Datasets, NumPy, and Matplotlib.
2. Loaded the EMNIST Letters dataset using TensorFlow Datasets.
3. Explored dataset labels and class information.
4. Converted dataset images and labels into NumPy arrays.
5. Normalized pixel values between 0 and 1.
6. Converted labels from 1–26 into 0–25.
7. Visualized sample handwritten letters.
8. Built a CNN architecture with convolutional and pooling layers.
9. Added fully connected Dense layers.
10. Used 26 output neurons with Softmax activation.
11. Compiled the model using Adam optimizer and sparse categorical cross-entropy loss.
12. Trained the model for 5 epochs.
13. Evaluated the model using testing data.
14. Visualized training and validation performance.
15. Generated predictions for handwritten letters.
16. Created a confusion matrix and classification report.

### CNN Architecture

| Layer | Configuration |
|---|---|
| Input | 28 × 28 × 1 |
| Conv2D | 32 filters, 3 × 3 |
| MaxPooling2D | 2 × 2 |
| Conv2D | 64 filters, 3 × 3 |
| MaxPooling2D | 2 × 2 |
| Flatten | Feature conversion |
| Dense | 64 neurons |
| Output | 26 neurons, Softmax |

### Results

- Training Accuracy: 93.66%
- Validation Accuracy: **92.31%**
- Training Epochs: 5

---

## Model 3: Advanced CNN – Layer Freezing and Architecture Experiments

**Notebook:** `03_CNN_Layer_Freezing.ipynb`

**Saved Model:** `Best_CNN_Model.keras`

### Objective

Explore advanced CNN techniques by modifying network architectures, freezing and unfreezing layers, and comparing the performance of different CNN models.

The MNIST dataset was used to perform controlled experiments with different CNN architectures.

### 1. Baseline CNN Model

- Recreated the original MNIST CNN architecture.
- Used two convolutional layers.
- Included max-pooling, flattening, and Dense layers.
- Trained the model for 5 epochs.
- Evaluated its performance to establish a baseline for comparison.

### 2. Layer Freezing

- Created a CNN with two convolutional layers.
- Set selected convolutional layers to non-trainable using `trainable = False`.
- Kept Dense layers trainable.
- Examined trainable and non-trainable parameters.
- Trained the model while keeping the convolutional weights unchanged.

### 3. Layer Unfreezing

- Changed previously frozen convolutional layers to trainable.
- Recompiled the CNN model.
- Used a smaller learning rate for further training.
- Continued training for 3 additional epochs.
- Evaluated the updated model.

### 4. Adding More CNN Layers

- Added an additional convolutional layer with 128 filters.
- Increased the Dense layer from 64 to 128 neurons.
- Examined changes in the model architecture and parameter count.
- Trained the deeper CNN model for 5 epochs.
- Evaluated its performance against the baseline model.

### 5. Model Performance Comparison

Compared four CNN experiments:

- Baseline CNN
- Frozen CNN
- Deeper CNN
- Unfrozen CNN

### Final Results

| CNN Model | Test Accuracy | Test Loss |
|---|---:|---:|
| Baseline CNN | 98.96% | 0.031599 |
| Frozen CNN | 98.08% | 0.061712 |
| Deeper CNN | **99.03%** | **0.028352** |
| Unfrozen CNN | 98.60% | 0.043090 |

### Best Performing Model

**Deeper CNN – 99.03% Test Accuracy**

The deeper CNN achieved the highest test accuracy among the four experiments.

Adding an additional convolutional layer and increasing the number of Dense neurons resulted in a slight improvement over the baseline model.

### Key Concepts Explored

- CNN architecture design.
- Convolutional layers.
- Max-pooling.
- Layer freezing.
- Layer unfreezing.
- Trainable and non-trainable parameters.
- Adding additional convolutional layers.
- Model compilation and training.
- Performance evaluation.
- Accuracy and loss comparison.

**Note:** The freezing experiment used newly initialized convolutional layers rather than pretrained weights. It demonstrates layer trainability control and is not a pretrained transfer-learning experiment.

---

## Technologies and Libraries Used

| Technology / Library | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook / Google Colab | Development environments |
| OpenCV | Image processing and patch extraction |
| NumPy | Matrix and numerical operations |
| Matplotlib | Image visualization and performance graphs |
| Scikit-learn | Dataset exploration and model evaluation |
| Pytesseract | Optical Character Recognition |
| Tesseract OCR | Text recognition engine |
| TensorFlow | Deep learning framework |
| Keras | CNN architecture development and training |
| TensorFlow Datasets | Loading the EMNIST dataset |
| Seaborn | Confusion matrix visualization |
| Pandas | Model performance comparison |

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Image_Processing_Project
```

### 3. Install Required Libraries

```bash
pip install numpy matplotlib opencv-python scikit-learn pandas seaborn pytesseract tensorflow tensorflow-datasets
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Alternatively, use Google Colab to open and execute the notebooks.

### 5. Run the Notebooks

Execute the notebooks in their respective folders:

**Non-MNIST:**
- `Image_Processing.ipynb`

**MNIST:**
- `MNIST_Processing.ipynb`

**CNN Experiments:**
- `01_MNIST_CNN.ipynb`
- `02_EMNIST_Letters_CNN.ipynb`
- `03_CNN_Layer_Freezing.ipynb`

Run notebook cells in sequential order.

### 6. Run the Image Patching Program

Execute the following command:

```bash
python Image_Patching/ImagePatching.py
```

Make sure the image path inside the Python file points to an existing image.

### Additional OCR Setup

For OCR functionality, install the Tesseract OCR application separately and update its executable path in the Non-MNIST notebook according to its installation location.

---

## Learning Outcomes

Through this project, the following concepts were explored:

- Digital image representation and pixel matrices.
- Color and grayscale image processing.
- Image enhancement and filtering.
- Noise generation and removal.
- Image sharpening and blurring.
- Brightness and intensity adjustments.
- Image resizing and cropping.
- Binary image thresholding.
- Optical Character Recognition.
- Handwritten digit dataset exploration.
- Handwritten letter recognition.
- Image patching and spatial division.
- CNN architecture development.
- Convolution and pooling operations.
- Layer freezing and unfreezing.
- Trainable and non-trainable parameters.
- Adding layers to CNN architectures.
- Model training and evaluation.
- Comparing CNN performance using accuracy and loss.

---

## Conclusion

This project provided practical experience in fundamental and advanced digital image processing and deep learning techniques using Python.

The Non-MNIST section focused on processing conventional images, applying image enhancement techniques, and extracting text using OCR. The MNIST section explored handwritten digit images and demonstrated different image processing operations.

The conventional image patching section demonstrated how larger images can be divided into smaller equal-sized regions, including 4-patch and 16-patch arrangements.

The CNN experiments extended the project into deep learning by implementing handwritten digit and letter recognition models using MNIST and EMNIST datasets. Advanced experiments explored layer freezing, unfreezing, and adding convolutional layers to evaluate their effects on model performance.

Overall, the project demonstrates practical applications of image processing, computer vision, and Convolutional Neural Networks through multiple datasets, implementations, and experimental comparisons.

---

**Project:** Image Processing and CNN Experiments  
**Programming Language:** Python  
**Frameworks:** TensorFlow and Keras  
**Development Environments:** Jupyter Notebook and Google Colab  
**Datasets:** MNIST and EMNIST Letters  
**Best CNN Test Accuracy:** 99.03%
