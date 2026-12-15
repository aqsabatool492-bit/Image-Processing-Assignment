# Image Processing Assignment

## Overview

This project demonstrates fundamental image processing techniques using Python, OpenCV, NumPy, Matplotlib, and Jupyter Notebook.

The assignment is divided into three main parts:

1. **Non-MNIST Image Processing:** Processing ordinary digital images and performing image enhancement, transformations, and Optical Character Recognition (OCR).
2. **MNIST Image Processing:** Working with the MNIST handwritten digit dataset and applying different image processing operations to handwritten digit images.
3. **Conventional Image Patching:** Dividing an ordinary digital image into smaller equal-sized patches, including 4 patches (2 × 2) and 16 patches (4 × 4).

The objective is to understand how digital images are represented, processed, enhanced, divided, and transformed using Python.

---

## Project Structure

```text
Image-Processing-Assignment/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   ├── Image_Processing.ipynb
│   └── MNIST_Processing.ipynb
│
├── image_patching/
│   └── ImagePatching.py
│
├── images/
│   ├── test_image.jpg
│   └── test_image2.jpg
│
├── outputs/
│   └── Processed images and results
│
└── dataset/
    └── MNIST dataset (downloaded automatically)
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
- Understood how RGB/BGR images are represented using three channels.
- Observed the difference between color and grayscale images.

### 4. Gaussian Blurring

- Applied Gaussian Blur using OpenCV.
- Experimented with different kernel sizes.
- Observed how blurring smooths an image and reduces fine details.

### 5. Noise Removal

- Applied Non-Local Means Denoising.
- Reduced unwanted noise in grayscale images.
- Compared denoising results using different strength values.

### 6. Salt-and-Pepper Noise

- Added artificial white and black pixels to an image.
- Observed how random noise affects image quality.

### 7. Image Sharpening

- Used a sharpening kernel with OpenCV's `filter2D()`.
- Enhanced edges and image details.

### 8. Brightness and Darkness Adjustment

- Increased image brightness.
- Decreased image brightness.
- Used `convertScaleAbs()` to adjust pixel intensities.

### 9. Image Cropping

- Extracted a selected region from the original image.
- Used NumPy array slicing to crop images.

### 10. Image Resizing

- Changed image dimensions.
- Generated smaller and larger versions of the original image.

### 11. Optical Character Recognition (OCR)

- Used the Pytesseract library.
- Configured the Tesseract OCR engine.
- Extracted text from images containing readable text.
- Applied grayscale conversion and thresholding to improve text recognition.

### 12. Image Thresholding

- Converted grayscale images into binary images.
- Used OpenCV's thresholding technique.
- Separated foreground text from the background.

---

# Part 2: MNIST Image Processing

**Notebook:** `MNIST_Processing.ipynb`

This part uses the standard MNIST dataset, which contains handwritten digit images from 0 to 9.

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

- Selected an individual MNIST image.
- Examined its pixel matrix.
- Reshaped the image from 784 pixel values into a 28 × 28 matrix.

### 5. Image Visualization

- Displayed individual handwritten digit images.
- Visualized the first ten MNIST digits.
- Displayed their corresponding labels using Matplotlib.

### 6. Noise Removal

- Applied a median filter using OpenCV.
- Reduced unwanted noise in the image.

### 7. Gaussian Blurring

- Applied Gaussian Blur.
- Smoothed the handwritten digit image.

### 8. Image Sharpening

- Created a sharpening kernel.
- Enhanced the edges and details of handwritten digits.

### 9. Binary Thresholding

- Applied binary thresholding.
- Converted grayscale digit images into black-and-white images.

### 10. Salt-and-Pepper Noise

- Added artificial white and black pixels.
- Observed the effect of noise on handwritten digits.

### 11. Noise Removal from Noisy Images

- Applied a median filter to the noisy image.
- Compared the noisy and denoised results.

### 12. Brightness Adjustment

- Increased the brightness of handwritten digits.
- Observed changes in pixel intensity.

### 13. Darkness Adjustment

- Decreased image brightness.
- Compared the darker image with the original.

### 14. Image Resizing

- Increased image dimensions from 28 × 28 to 56 × 56.
- Used nearest-neighbor interpolation.

### 15. Image Cropping

- Extracted the central region of the handwritten digit.
- Demonstrated image cropping using array slicing.

---

# Part 3: Conventional Image Patching

**Python File:** `image_patching/ImagePatching.py`

This part focuses on image patching using an ordinary digital image (conventional image), rather than the MNIST dataset.

Image patching is the process of dividing a larger image into smaller rectangular regions called **patches**.

### 1. Image Loading

- Loaded a conventional digital image using OpenCV.
- Displayed the original image.
- Examined its dimensions and pixel representation.

### 2. Image Preparation

- Retrieved the height and width of the original image.
- Adjusted image dimensions to ensure equal-sized patches.
- Prepared the image for division into smaller regions.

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
- Compared how the image is divided into smaller regions.

### Image Patching Summary

| Division | Rows | Columns | Total Patches |
|---|---:|---:|---:|
| 2 × 2 | 2 | 2 | 4 |
| 4 × 4 | 4 | 4 | 16 |

Image patching helps in understanding local image regions and is commonly used in computer vision, image analysis, and machine learning applications.

---

## Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Development environment |
| OpenCV | Image processing and patch extraction |
| NumPy | Matrix and numerical operations |
| Matplotlib | Image visualization |
| Scikit-learn | Loading the MNIST dataset |
| Pytesseract | Optical Character Recognition |
| Tesseract OCR | Text recognition engine |

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Image-Processing-Assignment
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebooks

Open the `notebooks` folder and execute:

- `Image_Processing.ipynb`
- `MNIST_Processing.ipynb`

Run the cells in sequential order.

### 6. Run the Image Patching Program

Open Anaconda Prompt or Command Prompt and execute:

```bash
python image_patching/ImagePatching.py
```

Make sure the image path inside `ImagePatching.py` points to an existing image in the `images` directory.

### Additional OCR Setup

For OCR functionality, install the Tesseract OCR application separately.

Update the Tesseract executable path in the Non-MNIST notebook according to its installation location.

---

## Learning Outcomes

Through this project, the following concepts were explored:

- Digital image representation and pixel matrices.
- Color and grayscale image processing.
- Image enhancement and filtering.
- Noise generation and removal.
- Image sharpening and blurring.
- Brightness and contrast-related intensity adjustments.
- Image resizing and cropping.
- Binary image thresholding.
- Optical Character Recognition.
- Handwritten digit dataset exploration and visualization.
- Image patching and spatial division.
- Understanding image regions using 2 × 2 and 4 × 4 grids.

---

## Conclusion

This project provided practical experience with fundamental digital image processing techniques using Python.

The Non-MNIST section focused on processing ordinary images and extracting text using OCR, while the MNIST section explored handwritten digit images and demonstrated various image enhancement and transformation techniques.

The conventional image patching section demonstrated how an ordinary image can be divided into smaller equal-sized regions, including 4 patches and 16 patches.

By implementing these operations, the project helped develop an understanding of how images can be manipulated, enhanced, analyzed, divided, and transformed through computer-based image processing methods.

---

**Project:** Image Processing Assignment  
**Language:** Python  
**Environment:** Jupyter Notebook and Python  
**Dataset:** MNIST (Modified National Institute of Standards and Technology)
