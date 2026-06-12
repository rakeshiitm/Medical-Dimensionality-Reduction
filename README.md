# 🔬 Medical Dimensionality Reduction

An interactive dashboard demonstrating how **PCA (Principal Component Analysis)** can simplify medical data while maintaining high diagnostic accuracy.

### 🌟 Key Results
- **Feature Reduction:** 30 features reduced to **7 components** (77% reduction).
- **Variance Retained:** **91%** of original data patterns preserved.
- **Accuracy:** Maintained **97.2% diagnostic accuracy** despite the reduction.

### 📊 Features
- **Interactive PCA:** Adjust variance targets to see real-time component selection.
- **Visualizations:** Scree plots, 2D cluster separation, and feature loading heatmaps.
- **Benchmarking:** Side-by-side comparison of Logistic Regression and SVM models.

### 🛠️ Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the dashboard
streamlit run app.py
```

### 📂 Structure
- `app.py`: The interactive Streamlit dashboard.
- `requirements.txt`: Necessary Python libraries.
