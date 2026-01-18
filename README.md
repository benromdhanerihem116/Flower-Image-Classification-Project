#  Flower Image Classification System: Roses vs. Tulips

##  Project Objective & Value Proposition

This mini-project showcases a **complete, end-to-end Machine Learning pipeline** applied to **Computer Vision**. The primary goal was to design, develop, and evaluate a system capable of accurately distinguishing between **Roses** and **Tulips** using a classical Machine Learning approach (non-Deep Learning).

This repository demonstrates proficiency in the following core skills, which are highly relevant for a Data Science/ML Engineer role:

* **Computer Vision (CV) Fundamentals**: Mastery of image preprocessing, standardization, and manual feature extraction using **HOG (Histogram of Oriented Gradients)**.
* **Classical ML Modeling**: Rigorous comparison and selection of the optimal algorithm among Random Forest, SVM, k-NN, and Logistic Regression.
* **Unbiased Evaluation**: Utilizing a separate, dedicated **100-image test set (`FlowerTest`)** to ensure the final performance metrics are reliable and representative of real-world generalization.

---

##  Key Results & Performance Metrics

The final model selected was the **Random Forest Classifier**, chosen for its overall robust performance and superior ability to correctly identify the **Rose** class.
| Evaluation Stage | Final Model | Key Metric | Result |
| :--- | :---: | :---: | :--- |
| Final Test Set (Unseen Data) | Random Forest | Accuracy | **69%** |
| Comparison (Rose Class) | Random Forest | F1-Score | **0.72%** |
| Comparison (Tulip Class) | Random Forest | F1-Score | **0.65%** |

### Critical Performance Analysis (Demonstrating Analytical Depth)

Analysis of the **Confusion Matrix** on the final test set revealed a critical insight: the model is **more likely to misclassify a Tulip as a Rose (21 errors)** than a Rose as a Tulip (10 errors). This deep-dive evaluation is essential for setting the direction of future work (e.g., focusing on features that better capture Tulip patterns).

---

##  Methodology and Technical Stack

### 1. Data Processing and Preparation
* **Dataset Size**: The project utilized 200 images for training/validation (balanced) and a separate 100-image `FlowerTest` set for final, unbiased validation.
* **Standardization**: All images were uniformly resized to **128x128 pixels** and converted to grayscale, optimizing the dataset for feature extraction.

### 2. Feature Engineering
* **Algorithm**: **Histogram of Oriented Gradients (HOG)**.
* **Impact**: HOG successfully generated high-quality, descriptive features by encoding the local shape and intensity gradients of the flowers, providing robustness against minor lighting variations.

### 3. Model Comparison
Four distinct classification algorithms were trained and their performances compared using a comprehensive `classification_report`:
* **Random Forest (Selected)**
* Support Vector Machine (SVM)
* k-Nearest Neighbors (kNN)
* Logistic Regression

### Technical Stack

| Category | Tools & Libraries |
| :--- | :--- |
| **Language** | Python 3.11.9 |
| **Computer Vision** | `cv2` (OpenCV), `skimage.feature` (HOG Implementation) |
| **Machine Learning** | `sklearn` (All Classifiers, Metrics, `train_test_split`) |
| **Data/Visualization** | `numpy`, `pandas`, `matplotlib`, `seaborn` |

---

##  Execution Instructions

The entire project pipeline is fully reproducible by following these steps:

1.  **Clone the Repository:** (Download the project files)
    ```bash
    git clone [https://github.com/benromdhanerihem116/Flower-Image-Classification-Roses-vs.-Tulips.git](https://github.com/benromdhanerihem116/Flower-Image-Classification-Roses-vs.-Tulips.git)
    cd Flower-Image-Classification-Roses-vs.-Tulips
    ```

2.  **Install Required Dependencies:** (Install the necessary Python tools)
    ```bash
    pip install numpy pandas matplotlib seaborn scikit-learn scikit-image opencv-python jupyter
    ```

3.  **Data Structure Setup (Crucial!):**
    The notebook uses two distinct datasets. Create the two folders, **`FlowerPhotos`** (for training/validation) and **`FlowerTest`** (for final evaluation), at the root of your project, and organize your images like this:
    ```
    .
    ├── MiniProjet.ipynb
    ├── README.md
    └── FlowerPhotos/   <-- TRAINING/VALIDATION DATA (200 images)
    │   ├── Roses/      
    │   └── Tulips/     
    └── FlowerTest/     <-- FINAL UNBIASED TEST DATA (100 images)
        ├── Roses/      
        └── Tulips/     
    ```
4.  **Run the Analysis:** (Open and execute the Notebook)
    ```bash
    jupyter notebook MiniProjet.ipynb
    ```
    ⚠️ **IMPORTANT NOTE ON EXECUTION:**
    The notebook contains a cell that attempts to set the working directory to an **absolute path** (`C:\\Users\\USER\\Desktop\\...`). Before running the data loading cells, you must **modify this line** to either:
    1. **Delete the cell entirely** (Recommended, as the data paths in Step 3 are relative).
    2. **Update the path** to match the local directory structure where you cloned the project.
    
    Follow the remaining cells for data loading, HOG feature extraction, model training, and final evaluation.

---


## Future Work & Next Steps (Demonstrating Proactivity)

To surpass the current 69% accuracy, the next logical steps involve transitioning to Deep Learning techniques:

1.  **Transfer Learning (CNNs)**: Implementing a pre-trained Convolutional Neural Network (e.g., VGG16 or ResNet) to extract more sophisticated and high-level visual features.
2.  **Data Augmentation**: Applying random transformations (rotation, zoom, shear) to artificially expand the training set size, significantly improving the model's generalization capabilities.

---
##  Contact
**Rihem Ben Romdhane**

* **E-mail :** <benromdhanerihem7@gmail.com> 
* **LinkedIn :** [Mon Profil LinkedIn](https://www.linkedin.com/in/rihem-ben-romdhane/)

**Chahnaz Ben Ahmed**
* **E-mail :** <chahnazbenahmed2468@gmail.com> 
* **LinkedIn :** [Sa Profil LinkedIn](https://www.linkedin.com/in/chahnaz-ben-ahmed-a60861392/)

**Context:** Project carried out as part of the Digital Image Processing module within the Software Engineering curriculum (CI1)