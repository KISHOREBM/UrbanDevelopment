# 🏙️ Urban Development Clustering using KMeans

This project applies machine learning techniques to analyze and cluster urban sub-areas in Bangalore, India, based on multiple amenities and living conditions such as population, rent, hospitals, transportation, and commercial shops. It helps identify ideal residential areas and offers suggestions for improving underdeveloped regions.

---

## 📁 Dataset

The dataset used in this project is:
```
UrbanplannerF1.csv
```
It contains the following features (columns):
- Sub areas
- Population
- Commercial Shops
- Education Institutions
- Hospital
- Bus
- Recreation
- Food
- Pharmacies
- Salon
- ATM
- Small shops
- Mart
- Air Quality index
- Theater
- 1BHK rent
- 2BHK Rent
- 3 BHK Rent

---

## 🧠 Objective

- Clean and preprocess the dataset (handling missing values, formatting rent and population data).
- Apply **KMeans clustering** to group areas into 3 clusters based on their development level.
- Use **PCA** for 2D visualization of clusters.
- Analyze cluster characteristics.
- Enable area-wise prediction of cluster category based on amenities.

---

## 📊 Clustering Overview

Clusters are broadly classified into:
- **Cluster 0**: Moderately developed areas, suitable for middle-income families.
- **Cluster 1**: Underdeveloped/suburban regions, fewer amenities and lower population.
- **Cluster 2**: Highly developed areas, rich in amenities and infrastructure, higher rent.

---

## 📦 Libraries Used

```python
pandas
sklearn (KMeans, PCA, silhouette_score, StandardScaler)
matplotlib
math
```

---

## 🔍 Key Functionalities

### 1. Data Cleaning
- Removed null values
- Converted rent columns to numeric (removing commas)
- Replaced missing rent data with mean values

### 2. Clustering Model
- Applied **KMeans clustering (3 clusters)**
- Used 17 features including population, rent, and other amenities
- Performed **PCA** for 2D visualization
- Calculated **Silhouette Score** for cluster validation

### 3. Area Recommendation System

You can input a sub-area name and the model will:
- Predict its cluster
- Print a development recommendation for that area

---

## 📈 Visualizations

- Cluster visualization in 2D using PCA
- Elbow method plot to find the optimal number of clusters
- Silhouette score for cluster validation

---

## 🚀 Getting Started

1. Clone this repository
```bash
git clone https://github.com/yourusername/urban-development-clustering.git
```

2. Install required packages
```bash
pip install pandas scikit-learn matplotlib
```

3. Place your dataset (`UrbanplannerF1.csv`) in the root directory.

4. Run the Python script or Jupyter Notebook to analyze and predict.

---

## 🧠 Example Usage

```python
Enter a subarea name from the given list: JP Nagar 5th Phase
Predicted Cluster: 2
Overview: Corresponds to densely populated, well-developed areas...
```

---

## 📌 Future Improvements

- Use interactive maps for geospatial visualization
- Integrate real-time rent and population APIs
- Extend the model to other cities

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙌 Acknowledgments

- Bangalore city datasets
- Scikit-learn library for machine learning
- Python community
