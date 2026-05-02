# Content Based Image Retrieval (CBIR)

## Overview

This project implements a **Content Based Image Retrieval (CBIR)** system using Python in Jupyter/Google Colab. Instead of searching images by filename or metadata, CBIR finds visually similar images using extracted image features such as:

* **Color Histograms** (RGB / HSV)
* **Texture Features** using **Local Binary Patterns (LBP)**
* **Cosine Similarity** for feature matching
* **Histogram Correlation** using OpenCV
* **Chi-Square Distance** for texture comparison

The notebook contains multiple CBIR examples for general image search, fashion images, medical images, and texture datasets.

---

## Features

### 1. Color-Based Image Retrieval

* Upload a dataset ZIP file containing images.
* Upload a query image.
* Extract 3D color histograms.
* Compare the query image with dataset images.
* Display **Top 3 most similar images**.

### 2. Texture-Based Retrieval

* Uses **LBP (Local Binary Pattern)** features.
* Best suited for fabric, surface, and texture images.
* Uses **Chi-Square distance** for similarity.

### 3. Domain-Specific Retrieval

* **Fashion E-commerce** → Color histogram matching.
* **Medical Imaging** → Grayscale histogram matching.

---

## Technologies Used

* Python 3.x
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn
* Scikit-image
* Google Colab File Upload API

---

## Installation

Install required packages:

```bash
pip install opencv-python-headless numpy matplotlib scikit-learn scikit-image
```

---

## How to Run

### Option 1: Google Colab (Recommended)

1. Open the notebook in Google Colab.
2. Run all cells.
3. Upload:

   * Dataset ZIP file or multiple images
   * Query image
4. View retrieved similar images.

### Option 2: Jupyter Notebook

1. Install dependencies.
2. Place images in working directory.
3. Update file paths if needed.
4. Run notebook cells.

---

## Project Workflow

```text
Input Query Image
       ↓
Feature Extraction
(Color / Texture / Gray Histogram)
       ↓
Similarity Computation
(Cosine / Correlation / Chi-Square)
       ↓
Ranking Results
       ↓
Top Matching Images Displayed
```

---

## Example Use Cases

* Reverse image search
* Fashion product recommendation
* Medical scan comparison
* Texture recognition
* Duplicate image detection
* Digital asset management

---

## File Structure

```text
Content-Based-Image-Retrieval/
│── CBIR.ipynb
│── dataset_images/
│── texture_dataset/
│── README.md
```

---

## Sample Output

* Query image displayed first.
* Top 3 similar images shown with similarity scores.

---

## Future Improvements

* Deep learning embeddings using CNN / ResNet / VGG16
* Faster retrieval with FAISS / Annoy
* Web interface using Streamlit or Flask
* Larger datasets support
* Relevance feedback system

---

## Author

Developed as a CBIR mini-project using classical computer vision techniques.

---

## License

This project is free to use for learning and academic purposes.
