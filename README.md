# netflix-content-pattern-analysis 
# Netflix Content Pattern Analysis Using Apriori and K-Means

An unsupervised data mining project that analyzes Netflix content metadata to discover recurring associations between creative entities and identify groups of content with similar characteristics.

## Overview

This project explores the structural patterns within the Netflix content catalog using two complementary unsupervised data mining techniques:

* **Association Rule Mining with Apriori** to discover recurring co-occurrence patterns among actors and directors.
* **K-Means Clustering** to segment Netflix titles based on their metadata characteristics.

The combination of these methods provides two different perspectives on the dataset. Apriori focuses on relationships between metadata entities, while K-Means focuses on similarities between content items.

## Objectives

The main objectives of this project are:

1. Identify recurring associations among actors and directors in Netflix content.
2. Measure the strength of discovered associations using Support, Confidence, and Lift.
3. Identify meaningful clusters of Netflix content based on metadata characteristics.
4. Determine an appropriate number of clusters using the Elbow Method and Silhouette Score.
5. Analyze and interpret the characteristics of the resulting content clusters.
6. Compare the patterns discovered through Association Rule Mining and K-Means Clustering.

## Dataset

The dataset contains Netflix titles and their associated metadata, including:

| Feature        | Description                           |
| -------------- | ------------------------------------- |
| `show_id`      | Unique identifier for each title      |
| `type`         | Content type: Movie or TV Show        |
| `title`        | Title of the content                  |
| `director`     | Director(s) associated with the title |
| `cast`         | Cast members appearing in the title   |
| `country`      | Country or countries of production    |
| `date_added`   | Date the title was added to Netflix   |
| `release_year` | Original release year                 |
| `rating`       | Content rating                        |
| `duration`     | Movie duration or number of seasons   |

## Methodology

The overall workflow of the project is:

```text
Netflix Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Feature Engineering
      │
      ├───────────────────┐
      ▼                   ▼
Association Mining    K-Means Clustering
      │                   │
      ▼                   ▼
Support               Elbow Method
Confidence            Silhouette Score
Lift                   Cluster Profiling
      │                   │
      └─────────┬─────────┘
                ▼
         Pattern Analysis
                │
                ▼
          Final Findings
```

## 1. Data Cleaning

The preprocessing stage includes:

* Handling missing values.
* Removing duplicate records.
* Correcting character encoding issues.
* Converting date fields into appropriate datetime formats.
* Separating movie duration and TV Show season information.
* Cleaning multi-valued fields such as `cast` and `country`.
* Creating additional features required for the analysis.

One of the engineered features is:

```text
content_age = year_added - release_year
```

which represents the approximate age of a title when it was added to Netflix.

## 2. Association Rule Mining

Association Rule Mining is used to identify entities that frequently appear together within the same title.

The cast and director information is transformed into transaction-like data, where each Netflix title represents a transaction containing its associated creative entities.

### Apriori

The Apriori algorithm is used to identify frequent itemsets and generate association rules.

Three primary metrics are used:

### Support

Support measures how frequently an itemset appears in the dataset.

[
Support(X) =
\frac{\text{Transactions containing X}}
{\text{Total transactions}}
]

### Confidence

Confidence measures how frequently the consequent appears when the antecedent is present.

[
Confidence(X \rightarrow Y) =
\frac{Support(X \cup Y)}
{Support(X)}
]

### Lift

Lift measures the strength of an association relative to the expected occurrence of the consequent.

[
Lift(X \rightarrow Y) =
\frac{Confidence(X \rightarrow Y)}
{Support(Y)}
]

Interpretation:

* `Lift > 1` → positive association
* `Lift = 1` → approximately independent
* `Lift < 1` → negative association

The resulting rules are filtered based on support, confidence, and lift to identify the most meaningful associations.

## 3. K-Means Clustering

K-Means is used to group Netflix titles according to similarities in their metadata.

Features considered in the clustering process include:

* Content type
* Release year
* Year added
* Content age
* Rating
* Country
* Duration-related features

Categorical variables are transformed into numerical representations before clustering, and numerical features are standardized to prevent variables with larger scales from dominating the distance calculation.

### Selecting the Number of Clusters

The number of clusters is evaluated using two approaches:

#### Elbow Method

The Elbow Method evaluates the reduction in within-cluster variation as the number of clusters increases.

#### Silhouette Score

Silhouette Score evaluates how well each observation fits within its assigned cluster compared with other clusters.

The final value of **K** is selected by considering both clustering evaluation metrics and the interpretability of the resulting clusters.

## Results

### Association Rule Mining

The Apriori analysis reveals recurring co-occurrence patterns among actors and directors within Netflix titles.

Several combinations of creative entities exhibit relatively strong association based on their Support, Confidence, and Lift values.

These patterns indicate recurring cast or creative collaborations within the Netflix catalog and can potentially serve as additional metadata features for downstream content analysis.

### K-Means Clustering

The clustering analysis produces several content segments with distinct metadata characteristics.

The resulting clusters differ across dimensions such as:

* Movie and TV Show composition
* Age rating distribution
* Geographic distribution
* Release period
* Content addition period
* Duration-related characteristics

Cluster profiling is used to identify the dominant characteristics of each group.

## Key Findings

The combined analysis provides two complementary perspectives:

### Micro-Level Patterns

Apriori identifies relationships between creative entities, revealing recurring co-occurrence patterns among actors and directors.

### Macro-Level Patterns

K-Means identifies groups of content with similar metadata characteristics, revealing differences in content type, rating, geographic distribution, and temporal characteristics.

Together, these approaches demonstrate how unsupervised data mining can uncover structural patterns within content metadata without requiring predefined target labels.

## Limitations

This analysis is based entirely on content metadata. Therefore, the findings should not be interpreted as direct measurements of audience preferences, content popularity, or Netflix's internal acquisition and production strategy.

The dataset does not contain information such as:

* Viewer behavior
* Number of viewers
* Watch time
* User ratings
* Revenue
* Content popularity
* Netflix acquisition or production decisions

Therefore, association patterns should be interpreted as metadata co-occurrence rather than evidence of audience preference or commercial success.

## Tools & Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Mlxtend
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Structure

```text
netflix-content-pattern-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_apriori_association_rules.ipynb
│   └── 04_kmeans_clustering.ipynb
│
├── results/
│   ├── figures/
│   └── tables/
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Conclusion

This project demonstrates the application of unsupervised data mining techniques to Netflix content metadata. Association Rule Mining provides insight into recurring relationships among creative entities, while K-Means Clustering reveals groups of content with similar characteristics.

The combination of both techniques provides a broader understanding of the structure and patterns within the Netflix content catalog.
