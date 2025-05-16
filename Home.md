Welcome to the Customer-Clustering-Pipeline-with-Dask-KMeans wiki!
# 📖 Customer Clustering Wiki

Welcome to the **Customer Clustering Pipeline with Dask KMeans** Wiki! This documentation serves as a knowledge base for understanding, using, and extending the customer segmentation project.

---

## 🧭 Navigation

* [[Getting Started](https://chatgpt.com/c/68270e90-5b1c-8004-a417-d1882bdfc8fc#getting-started)](#getting-started)
* [[Pipeline Design](https://chatgpt.com/c/68270e90-5b1c-8004-a417-d1882bdfc8fc#pipeline-design)](#pipeline-design)
* [[EDA Process](https://chatgpt.com/c/68270e90-5b1c-8004-a417-d1882bdfc8fc#eda-process)](#eda-process)
* [[Performance with Dask](https://chatgpt.com/c/68270e90-5b1c-8004-a417-d1882bdfc8fc#performance-with-dask)](#performance-with-dask)
* [[Future Enhancements](https://chatgpt.com/c/68270e90-5b1c-8004-a417-d1882bdfc8fc#future-enhancements)](#future-enhancements)

---

## 🚀 Getting Started

### Requirements

* Python 3.8+
* pip

### Installation

```bash
git clone https://github.com/yourusername/customer-clustering-project.git
cd customer-clustering-project
pip install -r requirements.txt
```

### Running the Pipeline

```bash
python data_preprocessing.py
python eda.py
```

---

## 🔧 Pipeline Design

### Modules

* **`data_preprocessing.py`**:

  * Loads raw data
  * Performs feature engineering (hour, day, month extraction)
  * Applies scaling with `StandardScaler`
  * Uses `Dask-ML` to run distributed KMeans with automatic `n_clusters` selection
  * Saves output as Parquet and CSV

* **`eda.py`**:

  * Loads labeled data
  * Generates distribution plots using Plotly
  * Summarizes cluster-wise stats
  * Offers pairplot and barplot visualizations

---

## 📊 EDA Process

Performed via `eda.py`:

* **Distribution Analysis**

  * Boxplots by cluster for price, hour, day, and month
* **Cluster Population**

  * Bar chart showing customer count per cluster
* **Pairplot**

  * Visual inspection of inter-feature relationships
* **Statistical Summary**

  * Mean, Median, Std, Min, Max per cluster

---

## ⚡ Performance with Dask

* `Dask DataFrame` is used to enable out-of-core computation
* `dask_ml.cluster.KMeans` allows scalable clustering
* Uses a subset of data for visual EDA to optimize runtime
* Parallelized preprocessing ensures responsiveness even with large files

---

## 📈 Future Enhancements

* Streamlit or Dash-based interactive dashboard
* Export final reports as HTML/PDF
* Auto-feature selection or dimensionality reduction (PCA/UMAP)
* Deployment-ready Airflow pipeline
* Cloud-based storage and compute (e.g., GCS + Vertex AI)

---

## 💬 Feedback & Contributions

We welcome issues, feedback, and PRs! Visit the [[GitHub Repository](https://github.com/yourusername/customer-clustering-project)](https://github.com/yourusername/customer-clustering-project).

---

Happy clustering! 🚀
![pairplot](https://github.com/user-attachments/assets/62e9d6c6-8610-4805-8ec1-2839e79e725e)
