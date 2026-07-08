# 🎭 Face Recognition with Machine Learning

A comprehensive comparison of classification algorithms for face recognition using the Olivetti Faces dataset.

## 📊 Dataset

**Olivetti Faces Dataset**
- 400 grayscale images (64×64 pixels)
- 40 different people
- 10 images per person
- Various facial expressions and angles

## 🎯 Project Overview

This project explores and compares multiple machine learning algorithms for facial recognition, demonstrating the effectiveness of different approaches on high-dimensional image data.

## 🔬 Algorithms Implemented

### 1. Support Vector Machines (SVM)
Tested with multiple kernels:
- **Linear Kernel**: Basic linear separation
- **Polynomial Kernel** (degree=5): Non-linear decision boundaries
- **RBF Kernel**: Radial basis function for complex patterns

### 2. Random Forest Classifier
- Ensemble of decision trees
- **Best baseline performance** among tested models
- Robust against overfitting

### 3. AdaBoost (Adaptive Boosting)
Multiple configurations tested:
- Default AdaBoost with decision trees
- Optimized hyperparameters:
  - Shallow trees (max_depth=2-3)
  - 200 estimators
  - SAMME algorithm for multiclass
- AdaBoost with Gaussian Naive Bayes

## 📈 Results Summary

| Algorithm | Test Accuracy | Notes |
|-----------|---------------|-------|
| SVM (Linear) | ~XX% | Baseline SVM |
| SVM (Poly) | ~XX% | Non-linear kernel |
| SVM (RBF) | ~XX% | Best SVM variant |
| Random Forest | **~95%+** | Best overall performance |
| AdaBoost (Default) | ~XX% | Suffered from curse of dimensionality |
| AdaBoost (Optimized) | ~XX% | Improved with hyperparameter tuning |

## 🔑 Key Findings

1. **Random Forest excels** on this high-dimensional face recognition task
2. **Curse of Dimensionality**: Initial AdaBoost struggled with 4096 features (64×64 pixels)
3. **Shallow trees work better**: For high-dimensional data, max_depth=2-3 optimal
4. **Estimator choice matters**: Switching from default to Gaussian NB base estimator significantly impacted AdaBoost

## 🛠️ Technologies Used

```python
- Python 3.x
- scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn
```

## 🚀 Getting Started

### Installation

```bash
pip install scikit-learn numpy pandas matplotlib seaborn
```

### Running the Code

```bash
python 4.py
```

Or open `4.ipynb` in Jupyter Notebook/Google Colab.

## 📁 Project Structure

```
.
├── 4.py                # Main implementation file
├── 4.ipynb             # Jupyter notebook version
└── README.md           # This file
```

## 🎨 Visualizations

The project includes:
- Sample images from all 40 individuals
- Multiple facial expressions per person
- Visual comparison of faces across the dataset

## 🧠 Learning Outcomes

- Understanding the impact of kernel selection in SVM
- Ensemble method advantages (Random Forest, AdaBoost)
- Hyperparameter tuning strategies
- Handling high-dimensional data challenges
- Algorithm selection for image classification

## 📝 Course Context

This project was completed as part of an AI/Machine Learning course, focusing on:
- Supervised learning algorithms
- Model comparison and evaluation
- Practical application of theory to real-world data

## 🤝 Contributing

Feel free to fork this project and experiment with:
- Different hyperparameter configurations
- Additional algorithms (Neural Networks, KNN, etc.)
- Feature engineering techniques (PCA, LDA)
- Cross-validation strategies

## 📄 License

This project is for educational purposes.

## 👤 Author

[Alireza Babazadeh Zarei]

---

⭐ Star this repo if you found it helpful!
