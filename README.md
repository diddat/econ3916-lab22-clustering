# Clustering Economies with K-Means

## Objective

I wanted to see how groups based on development indicators compare with World Bank income groups.

## Methodology

- I kept 209 economies and filled missing values with each indicator’s median, including 18.2% of Gini values.
- I standardized 10 indicators, tested K from 2 to 10, and plotted four clusters on two principal components that captured 54.8% of the variance.
- I used one prompt to generate a function that chooses K by silhouette score. In one round of checks, every score matched the lab results.

## Key Findings

K = 2 had the highest silhouette score (0.2729), compared with 0.2065 for K = 4. The four clusters held 53, 11, 51, and 94 economies. The largest cluster included 27 high-income and 50 upper-middle-income economies, so the clusters only partly matched the World Bank income groups.
