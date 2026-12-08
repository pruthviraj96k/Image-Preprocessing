# Image Preprocessing Project

## 1. Project Overview

This project focuses on collecting, exploring, and performing basic
preprocessing on images using Python.

Images from three visually distinct categories --- cats, dogs, and birds
--- are collected and organized into separate folders. The images are
then inspected, cleaned, resized, converted into NumPy arrays, and
prepared in a Pandas DataFrame for further image processing and Machine
Learning tasks.

## 2. Problem Statement

Image data is often available in different formats, sizes, and color
modes. Before using images for analysis or Machine Learning, they need
to be organized, checked, and converted into a consistent format.

This project aims to build a basic image-processing workflow by
collecting images from different categories and applying common
preprocessing operations.

## 3. Project Objectives

-   Collect images from three different categories using `icrawler`.
-   Organize images into separate category folders.
-   Explore the image dataset and count the available images.
-   Identify and remove empty or corrupted image files.
-   Display sample images from each category.
-   Inspect image dimensions, channels, and color modes.
-   Convert images into RGB format.
-   Resize images to a fixed size of 128 × 128 pixels.
-   Convert images into NumPy arrays.
-   Flatten image arrays into one-dimensional arrays.
-   Create a Pandas DataFrame containing image data and labels.

## 4. Dataset Information

**Dataset Categories:** - Cats - Dogs - Birds

**Dataset Structure:**

``` text
data/
└── raw/
    ├── cats/
    ├── dogs/
    └── birds/
```

**Image Count:**

  Category      Number of Images
  ----------- ------------------
  Cats                        78
  Dogs                        83
  Birds                       79
  **Total**              **240**

The dataset contains images collected using the `icrawler` library. The
images are stored in separate folders according to their categories.

## 5. Technologies and Libraries Used

-   Python
-   Jupyter Notebook
-   icrawler
-   Pillow (PIL)
-   NumPy
-   Pandas
-   Matplotlib
-   OS module
-   Random module

## 6. Project Workflow

1.  Import the required Python libraries.
2.  Create folders for the image categories.
3.  Collect images using `BingImageCrawler` from `icrawler`.
4.  Count the images available in each category.
5.  Check and remove empty or corrupted image files.
6.  Display a 3 × 3 grid containing sample images from the categories.
7.  Inspect five random images and their properties.
8.  Count RGB, grayscale, and RGBA images.
9.  Open images using PIL.
10. Convert images into RGB format.
11. Resize images to 128 × 128 pixels.
12. Convert images into NumPy arrays.
13. Flatten the image arrays into one-dimensional arrays.
14. Create a Pandas DataFrame with image arrays and category labels.
15. Display the total number of records and category-wise counts.

## 7. Image Preprocessing

The following image preprocessing techniques were used:

**Image Verification:** Used to identify and remove empty or corrupted
image files.

**PIL (Pillow):** Used to open and process image files.

**RGB Conversion:** Converts images into a consistent three-channel RGB
format.

**Image Resizing:** Resizes each image to 128 × 128 pixels so that all
images have the same dimensions.

**NumPy Conversion:** Converts processed images into numerical arrays.

**Flattening:** Converts each 3D image array into a 1D array containing
49,152 values (128 × 128 × 3).

## 8. Final Dataset Preparation

After preprocessing, each image is represented as a flattened NumPy
array and paired with its category label.

The final Pandas DataFrame contains two columns:

-   **image:** Flattened NumPy array representing the image.
-   **label:** Category name of the image (`cats`, `dogs`, or `birds`).

**Final DataFrame Shape:** `(240, 2)`

**Image Array Shape:** `(128, 128, 3)`

**Flattened Array Shape:** `(49152,)`

## 9. Dataset Summary

-   Total images: 240
-   Image categories: 3
-   RGB images: 240
-   Grayscale images: 0
-   RGBA images: 0
-   Final image dimensions: 128 × 128
-   Number of channels: 3
-   Features in each flattened image array: 49,152

## 10. Key Learnings

-   Collecting images programmatically using `icrawler`.
-   Organizing image datasets into category-wise folders.
-   Exploring and cleaning image datasets.
-   Understanding image dimensions, channels, and color modes.
-   Opening and processing images using PIL.
-   Converting images into RGB format.
-   Resizing images to a standard dimension.
-   Converting images into NumPy arrays.
-   Understanding image flattening.
-   Preparing image data and labels using Pandas.

## 11. Future Improvements

-   Collect a larger and more balanced image dataset.
-   Add more image categories.
-   Apply image augmentation techniques such as rotation, flipping, and
    cropping.
-   Normalize pixel values from the range 0--255 to 0--1.
-   Build a Machine Learning or Deep Learning image classification
    model.
-   Evaluate the model using suitable classification metrics.

## 12. Project Files

``` text
Image-Preprocessing-Project/
│
├── image_preprocessing.ipynb
├── README.md
└── data/
    └── raw/
        ├── cats/
        ├── dogs/
        └── birds/
```

**👨‍💻 Author :** 
Pruthviraj Kakuste

**linkedin:** https://www.linkedin.com/in/pruthviraj-kakuste-15799134b/

Data Analytics | Python | SQL | Machine Learning | Power BI
