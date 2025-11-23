# Lab 5: Clustering Techniques - Hierarchical and DBSCAN

## Purpose

This lab explores two fundamental clustering algorithms: **Agglomerative Hierarchical Clustering** and **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**. The primary objective is to understand how these algorithms work, how to tune their parameters, and how to evaluate their performance using the Wine dataset from sklearn.

The lab demonstrates:
- Data preprocessing and standardization for clustering
- Implementation and parameter tuning of hierarchical clustering
- Implementation and parameter tuning of DBSCAN
- Visualization of clustering results using scatter plots and dendrograms
- Evaluation using multiple metrics (Silhouette Score, Homogeneity Score, Completeness Score)
- Comparative analysis of different clustering approaches

## Key Insights

### Hierarchical Clustering Results

- **Parameter Sensitivity**: Testing `n_clusters` values from 2 to 5 revealed clear performance differences:
  - `n_clusters=2`: Silhouette Score = 0.2670
  - `n_clusters=3`: Silhouette Score = 0.2774 (optimal)
  - `n_clusters=4`: Silhouette Score = 0.2258
  - `n_clusters=5`: Silhouette Score = 0.1867
  The optimal value of `n_clusters=3` aligns perfectly with the Wine dataset's natural structure (3 wine classes).
  
- **Performance Metrics**: With `n_clusters=3`, hierarchical clustering achieved:
  - Silhouette Score: 0.2774
  - Homogeneity Score: 0.7904 (79% of clusters contain only members of a single class)
  - Completeness Score: 0.7825 (78% of class members are assigned to the same cluster)
  
- **Dendrogram Interpretation**: The dendrogram visualization provides valuable insights into the hierarchical relationships between data points. It shows how clusters merge at different distance thresholds, allowing for flexible cluster selection without re-running the algorithm.

- **Algorithm Characteristics**: Hierarchical clustering with Ward linkage produces consistent, deterministic results. All 178 data points are assigned to clusters (no noise points), making it suitable when all samples should be categorized.

### DBSCAN Results

- **Parameter Exploration**: Extensive testing of `eps` (0.5 to 2.0) and `min_samples` (3 to 10) revealed significant sensitivity to parameter selection. The best performing combination was `eps=2.0` with `min_samples=7`, which produced 3 clusters with 110 noise points.

- **Best Model Performance**: The optimal DBSCAN configuration achieved:
  - Silhouette Score: 0.4415 (59% higher than hierarchical clustering)
  - Homogeneity Score: 0.9154 (92% - significantly better than hierarchical)
  - Completeness Score: 0.9357 (94% - significantly better than hierarchical)
  - Number of clusters: 3 (matching the true number of classes)
  - Noise points: 110 (62% of the dataset classified as outliers)

- **Noise Detection**: One of DBSCAN's key advantages is its ability to identify noise/outlier points. In this case, it identified 110 points (62% of the dataset) as noise, which suggests the Wine dataset may have many samples that don't fit cleanly into distinct clusters, or that the density-based approach is being conservative with cluster formation.

- **Cluster Quality**: Despite classifying many points as noise, DBSCAN achieved superior homogeneity and completeness scores, indicating that the points it did cluster were very well-separated and aligned with the true class structure.

### Comparative Analysis

- **Performance Comparison**: 
  - **Silhouette Score**: DBSCAN (0.4415) significantly outperformed Hierarchical (0.2774), indicating better-defined cluster boundaries
  - **Homogeneity**: DBSCAN (0.9154) outperformed Hierarchical (0.7904), showing clusters contain more pure class members
  - **Completeness**: DBSCAN (0.9357) outperformed Hierarchical (0.7825), indicating better class coverage within clusters
  
- **Trade-offs**: 
  - **Hierarchical Clustering**: Offers interpretability (via dendrogram), consistency, and assigns all points to clusters. However, it achieved lower evaluation metrics.
  - **DBSCAN**: Provides superior clustering quality metrics and automatic outlier detection, but at the cost of classifying 62% of the data as noise, which may or may not be desirable depending on the application.

- **Algorithm Selection**: For the Wine dataset, DBSCAN's superior metrics suggest it better captures the underlying data structure, though the high number of noise points requires careful interpretation. Hierarchical clustering provides a more conservative approach that ensures all samples are categorized, which may be preferable in some contexts.

- **Visualization**: PCA-reduced 2D visualizations help understand how each algorithm partitions the data space, though they may not fully capture the high-dimensional clustering structure. The visualizations clearly show DBSCAN's noise points and the different cluster shapes identified by each algorithm.

## Challenges and Decisions

### Challenges Faced

1. **Parameter Selection for DBSCAN**: Choosing appropriate `eps` and `min_samples` values was challenging. Too small `eps` values resulted in many small clusters or all points being classified as noise, while too large values merged distinct clusters. A systematic grid search approach was used to explore the parameter space.

2. **Visualization in High Dimensions**: The Wine dataset has 13 features, making direct visualization impossible. PCA was used to reduce dimensions to 2D for visualization purposes, though this may not fully represent the clustering structure in the original feature space.

3. **Metric Calculation for DBSCAN**: Calculating metrics for DBSCAN required careful handling of noise points (labeled as -1). These points were excluded from silhouette score calculations but included in homogeneity and completeness scores for comparison with true labels.

4. **Dendrogram Complexity**: Creating dendrograms for the full dataset (178 samples) resulted in dense, hard-to-interpret visualizations. A sampling approach was used to create clearer dendrograms while maintaining the hierarchical structure representation.

### Decisions Made

1. **Standardization**: All features were standardized using `StandardScaler` to ensure that clustering algorithms are not biased by features with larger scales. This is crucial for distance-based algorithms.

2. **Linkage Method**: Ward linkage was chosen for hierarchical clustering as it minimizes within-cluster variance and is well-suited for datasets with spherical clusters.

3. **Evaluation Approach**: Multiple evaluation metrics were used to provide a comprehensive assessment:
   - **Silhouette Score**: Measures how similar an object is to its own cluster compared to other clusters
   - **Homogeneity Score**: Measures how well clusters contain only data points that are members of a single class
   - **Completeness Score**: Measures how well all data points that are members of a given class are assigned to the same cluster

4. **Best Model Selection**: For DBSCAN, the best model was selected based on silhouette score while ensuring at least 2 clusters were formed. This balanced metric quality with meaningful cluster structure.

5. **Visualization Strategy**: PCA was used for all 2D visualizations to maintain consistency across different clustering results, allowing for easier comparison.

## Technical Notes

- The lab uses Python 3 with scikit-learn, scipy, pandas, matplotlib, and seaborn
- All code is organized in a Jupyter Notebook for interactive exploration
- Results are reproducible through fixed random seeds where applicable
- The notebook includes comprehensive markdown explanations for each step

## Running the Lab

1. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open and run the Jupyter Notebook:
   ```bash
   jupyter notebook notebook.ipynb
   ```

## Files

- `notebook.ipynb`: Main lab notebook with all code and analysis
- `requirements.txt`: Python package dependencies
- `README.md`: This file
- `.gitignore`: Git ignore patterns for Python projects

