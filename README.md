# 🧬 Quantum-ML-Drug-Discovery
### A Hybrid Classical–Quantum Machine Learning Framework for Molecular Property Prediction

## 📌 Project Overview

This project explores the integration of Classical Machine Learning and Quantum Machine Learning for molecular property prediction in drug discovery.

The framework investigates how classical algorithms and quantum computing techniques can be combined to analyze molecular structures and predict important chemical properties.

The experiments focus on predicting:

- Quantitative Estimate of Drug-likeness (QED)
- Lipophilicity (LogP)

## 🎯 Objectives

- Explore Quantum Machine Learning applications in drug discovery.
- Extract meaningful molecular features using cheminformatics.
- Compare classical and quantum machine learning approaches.
- Investigate hybrid quantum-classical learning architectures.
- Study model performance across different training dataset sizes.
- Evaluate the impact of quantum noise on prediction performance.

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| RDKit | Molecular preprocessing |
| NumPy & Pandas | Data processing |
| Scikit-learn | Classical ML |
| XGBoost | Gradient boosting |
| PennyLane | Quantum machine learning |
| Matplotlib | Data visualization |
| Jupyter Notebook | Experimentation |

## 🧠 Machine Learning Approaches

### Classical Models
- Random Forest
- Support Vector Regression (SVR)
- XGBoost

### Quantum Models
- Variational Quantum Regression (VQR)
- Quantum Kernel Ridge Regression (QKRR)

### Hybrid Experiments
Combining classical and quantum learning approaches to investigate their complementary strengths in molecular property prediction.

## 🔬 Experimental Workflow

1. Molecular dataset preparation.
2. Molecular preprocessing using RDKit.
3. Molecular feature extraction.
4. Classical model training.
5. Quantum circuit implementation and training.
6. Hybrid model evaluation.
7. Training-size experiments and learning curve analysis.
8. Quantum noise robustness experiments.
9. Performance comparison and visualization.

## 📊 Evaluation Metrics

The experiments investigate model performance using regression evaluation metrics, including:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## 📂 Repository Structure

```text
Quantum-ML-Drug-Discovery/
│
├── README.md
├── LICENSE
├── .gitignore
│
└── Hybrid Classical-Quantum machine
    learning for molecular property detection.ipynb
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Harshavardhan131527/Quantum-ML-Drug-Discovery.git
```

### 2. Install dependencies

```bash
pip install numpy pandas scipy scikit-learn
pip install rdkit xgboost shap pennylane
pip install matplotlib joblib jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells in sequence.

**Note:** Dataset setup and any additional dependencies should be configured according to the notebook instructions.

## 🔭 Future Scope

- Experiment with larger molecular datasets.
- Explore advanced quantum neural network architectures.
- Investigate quantum hardware execution.
- Improve model generalization and scalability.
- Extend molecular property prediction to additional drug discovery applications.

## 👨‍💻 Project Contributors

Add the names of all project team members here.

## 📜 License

This repository uses the MIT License for its original code. Third-party datasets, research materials and dependencies remain subject to their respective licenses and terms.
