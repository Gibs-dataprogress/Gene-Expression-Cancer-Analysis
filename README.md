# Gene Expression and Cancer Status Analysis

## 1. Project Overview

This project explores the relationship between gene expression levels and cancer status using Power BI

The analysis focuses on two variables, Gene One and Gene Two,
to investigate how their expression patterns differ between cancer-positive and cancer-negative samples.

## Dataset Source

**Dataset:** Genomic Data for Cancer

**Source:** [Kaggle - Genomic Data for Cancer](https://www.kaggle.com/datasets/brsahan/genomic-data-for-cancer)

**Licence:** Apache 2.0

### Dataset Description

This dataset contains gene expression measurements for two genes,
alongside a binary variable indicating cancer status.

The dataset is intended for cancer classification and
bioinformatics applications.

### Variables
- Gene One: Expression level of the first gene.
- Gene Two: Expression level of the second gene.
- Cancer Present: Binary cancer status (0 = absent, 1 = present).

### Project Use

This project uses Power BI to explore differences in gene
expression between cancer-positive and cancer-negative samples.

The analysis focuses on descriptive statistics, data
visualisation and Pearson correlation rather than
machine learning classification.

## 2. Objectives

- Examine the distribution of cancer-positive and cancer-negative samples.
- Compare the average gene expression between both groups
- Investigate the relationship between Gene One and Gene Two
- Calculate the Pearson correlation coefficient.
## 3. Tools used
- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
## 4. Data Preparation

The dataset was imported into Power BI using Power Query

Data quality checks included:
- Checking for missing values.
- Identifying data errors.
- Verifying column data types.
- Examining data distributions.

An Index column was created to identify individual
samples in the scatter plot.

## 5. Results

### Cancer Status Distribution

The dataset contained approximately equal numbers of
cancer-positive and cancer-negative samples.

### Gene One Expression

Average expression:
- Cancer-negative: 4.6
- Cancer-positive: 6.6

Gene One showed higher average expression in
cancer-positive samples.

### Gene Two Expression

Average expression:
- Cancer-negative: 6.6
- Cancer-positive: 4.2

Gene Two showed lower average expression in cancer-positive samples.

### Correlation Analysis

Pearson correlation coefficient: r = -0.38

This indicates a moderate negative linear relationship between Gene One and Gene Two expression.

## 6. Limitations

- The analysis is descriptive.
- Statistical significance was not assessed.
- Correlation does not establish causation.
- The biological significance of the findings requires
  further investigation.

## 7. Conclusion

The analysis identified differences in average gene
expression between cancer-positive and cancer-negative
samples.

Gene One showed higher average expression in
cancer-positive samples, while Gene Two showed lower
average expression.

The overall correlation analysis identified a negative
linear relationship between the two genes.

These findings demonstrate how Power BI can be used
to explore and visualise biological datasets.








## 8. Data Visualisations

### Cancer Status Distribution
[Cancer_Status.png](https://github.com/Gibs-dataprogress/Gene-Expression-Cancer-Analysis/blob/main/Cancer_Status.png)

### Gene One Expression
[Gene_One.png](https://github.com/Gibs-dataprogress/Gene-Expression-Cancer-Analysis/blob/main/Gene_One.png)

### Gene Two Expression
[Gene_Two.png](https://github.com/Gibs-dataprogress/Gene-Expression-Cancer-Analysis/blob/main/Gene_Two.png)

### Gene Expression Correlation
[Expression correlation](https://github.com/Gibs-dataprogress/Gene-Expression-CancerAnalysis/blob/e44e335a446cb9e0f891f20be38e14cd9d1d83cb/Gene_Correlation.png)

### Correlation Coefficient
[Correlation_Result.png](https://github.com/Gibs-dataprogress/Gene-Expression-Cancer-Analysis/blob/503c97dd3ed03e39cf8595d9a6fcb1c1a4b7a7c1/Correlation_Result.png)

9. ### How to Explore This Project
- Download the **Gene_Expression_Analysis.pbix file** from this repository. 
- Open the file using Power BI Desktop. 
- Explore the cancer status distribution and gene expression visualisations. 
- Review the DAX measure used to calculate Pearson's correlation coefficient. 
- Use the interactive charts to investigate relationships between gene expression and cancer status.
