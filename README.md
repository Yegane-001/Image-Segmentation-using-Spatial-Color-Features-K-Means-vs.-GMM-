# 🖼️ Unsupervised Image Segmentation via 5D Spatial-Color Clustering (K-Means vs. GMM)

This repository demonstrates unsupervised image segmentation by clustering pixels in a 5-dimensional feature space combining spatial coordinates and RGB color values.

---

## 🛠️ Feature Engineering & Methodology

1. **5D Feature Vector Representation:**
   Each pixel at position $(r, c)$ with color $(R, G, B)$ is represented as:
   $$\mathbf{x} = \left[ \bar{r}, \bar{c}, \bar{R}, \bar{G}, \bar{B} \right] \in [0, 1]^5$$
   Features are linearly scaled to the unit hypercube $[0, 1]^5$ to balance spatial locality and color similarity.

2. **Clustering Frameworks:**
   - **K-Means:** Minimum Euclidean distance centroid assignment.
   - **Gaussian Mixture Models (GMM):** Expectation-Maximization (EM) algorithm fitting with Maximum A Posteriori (MAP) pixel label assignment.
   - Evaluated across cluster sizes $K \in \{2, 3, 4, 5\}$.

---

## 📊 Comparative Analysis

- **Spatial Continuity:** Feature normalization prevents coordinate scale dominance, ensuring smooth spatial segments while preserving color boundaries.
- **K-Means vs. GMM:**
  - **K-Means** forms rigid, spherical clusters due to standard Euclidean metrics.
  - **GMM** uses covariance matrices to fit flexible, elliptical decision boundaries, yielding natural segmentation along complex boundaries (e.g., airplane wings, bird contours, and branches).
