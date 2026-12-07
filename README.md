# AIC354-ML-Assignment

**Machine Learning — Assignment No. 3: Clustering & Artificial Neural Networks (ANN)**

- **Submitted By:** Ghulam Murtaza (`SP24-BCS-090`)
- **Submitted To:** Ms. Raheela Shehzadi
- **Institution:** COMSATS University Islamabad, Sahiwal Campus
- **Completed Assignment:** [Assignment-03.pdf](./Assignment-03.pdf)

---

## Repository Structure

```text
AIC354-ML-Assignment/
│
├── README.md
├── Assignment-03.pdf
│
└── Images/
    ├── Clustering.png
    └── ANN-Backpropagation.png
```

---

## 1. Introduction to Clustering

**Clustering** is an **unsupervised machine learning** technique that groups unlabeled data points into clusters such that objects within the same cluster are highly similar to one another, while objects in different clusters are dissimilar. Unlike supervised learning, clustering operates without predefined class labels and is widely used to uncover hidden patterns and natural groupings in data (such as customer segmentation, geographic hotspot detection, and student grouping).

![Clustering Algorithms Comparison](./Images/Clustering.png)

### Key Clustering Algorithms Covered

| Algorithm | Core Idea | Needs $K$ in Advance? | Noise / Outlier Handling | Cluster Shapes |
| :--- | :--- | :--- | :--- | :--- |
| **K-Means** | Partition-based; assigns points to the nearest centroid and updates centroids iteratively | Yes | Assigns all points to a cluster (sensitive to outliers) | Sphere-like / compact |
| **DBSCAN** | Density-based; groups high-density regions separated by low-density regions | No | Built-in explicit noise detection | Arbitrary / irregular shapes |
| **Hierarchical** | Builds a tree (dendrogram) via bottom-up merging or top-down splitting | No (cut dendrogram later) | Not built-in | Depends on linkage criterion |

---

## 2. Introduction to Artificial Neural Networks (ANN)

An **Artificial Neural Network (ANN)** is a computational model inspired by biological neural networks, composed of interconnected artificial neurons organized into an **input layer**, one or more **hidden layers**, and an **output layer**. Each connection carries a learnable **weight ($w$)**, and each neuron adds a learnable **bias ($b$)** before applying a nonlinear **activation function** (such as **ReLU** or **Sigmoid**) to model complex relationships in data.

![Artificial Neural Network and Backpropagation](./Images/ANN-Backpropagation.png)

### How an ANN Learns

1. **Forward Propagation:** Input features pass layer-by-layer through weighted connections, biases, and activation functions to generate a prediction ($\hat{y}$):
   $$z = \sum_{i=1}^{n} w_i x_i + b, \quad a = f(z)$$
2. **Loss Function:** Quantifies how far the model's prediction ($\hat{y}$) is from the ground truth ($y$) (e.g., Half Squared Error or Binary Cross-Entropy).
3. **Backpropagation:** Propagates error information backward from the output layer through the hidden layers using the **chain rule of calculus** to compute gradients ($\frac{\partial L}{\partial w}$ and $\frac{\partial L}{\partial b}$).
4. **Gradient Descent:** Updates each weight and bias in the opposite direction of its gradient, scaled by the **learning rate ($\eta$)**:
   $$w_{\text{new}} = w_{\text{old}} - \eta \cdot \frac{\partial L}{\partial w}, \quad b_{\text{new}} = b_{\text{old}} - \eta \cdot \frac{\partial L}{\partial b}$$

---

## 3. Summary of Concepts Learned

### Part A — Clustering
- **K-Means Clustering (Customer Segmentation):**
  - Minimizes intra-cluster distance and maximizes inter-cluster distance using Euclidean distance.
  - Optimal $K$ is selected using internal validation methods such as the **Elbow Method (SSE)** and **Silhouette Score**.
  - Key limitations include requiring $K$ upfront, sensitivity to outliers and unscaled features, and assuming spherical clusters.
- **DBSCAN (Geographic Waste Complaint Hotspots):**
  - Controlled by **Epsilon ($\varepsilon$)** (neighbourhood radius) and **MinPts** (minimum points required to form a dense region).
  - Classifies points into **Core Points** (expand clusters), **Border Points** (join cluster edges), and **Noise Points** (isolated outliers).
- **Hierarchical Clustering (Grouping Students):**
  - **Agglomerative (Bottom-Up)** merges individual points step-by-step into larger clusters; **Divisive (Top-Down)** splits one cluster recursively.
  - A **Dendrogram** visualizes merge distances, and a horizontal cut across the longest vertical branches determines the number of clusters.
  - **Single Linkage** (minimum distance) can cause chaining, whereas **Complete Linkage** (maximum distance) produces compact, tightly bound clusters.

### Part B — Artificial Neural Networks & Backpropagation
- **Network Components:** Input features ($x$), connection weights ($w$), bias ($b$), and nonlinear activations (**ReLU** in hidden layers, **Sigmoid** for binary probability outputs).
- **Loss, Gradient, and Backpropagation:**
  - **Loss** measures prediction error.
  - **Gradient** indicates the rate and direction of change in loss with respect to each parameter.
  - **Backpropagation** applies the chain rule backward so hidden layers learn which weights contributed to the error.
- **Learning Rate ($\eta$):**
  - Too high causes overshooting, oscillation, or divergence.
  - Too low results in slow convergence and risk of stalling in a poor local minimum.
