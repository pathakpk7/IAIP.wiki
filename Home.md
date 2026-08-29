# Intern Alpha — Data Analytics Internship

Welcome to the official project documentation for my **Intern Alpha Data Analytics Internship**.

This repository contains the completed internship tasks, including data analysis, exploratory analysis, visualization, machine learning, customer segmentation, business insights, and project deliverables.

---

## Internship Status

### Completed

| Task | Project | Status |
|---|---|---|
| Task 1 | Sales Data Analysis | Completed |
| Task 2 | Customer Segmentation | Completed |

Both assigned projects have been completed, documented, and uploaded to the main GitHub repository.

---

# Table of Contents

- [Internship Overview](#internship-overview)
- [Task 1 — Sales Data Analysis](#task-1--sales-data-analysis)
  - [Objective](#task-1-objective)
  - [Dataset](#task-1-dataset)
  - [Analysis Performed](#task-1-analysis-performed)
  - [Key Findings](#task-1-key-findings)
  - [Visualizations](#task-1-visualizations)
  - [Task 1 Repository](#task-1-repository)
- [Task 2 — Customer Segmentation](#task-2--customer-segmentation)
  - [Objective](#task-2-objective)
  - [Dataset](#task-2-dataset)
  - [Features Used](#features-used)
  - [Analytical Workflow](#task-2-analytical-workflow)
  - [Feature Scaling](#feature-scaling)
  - [Cluster Selection](#cluster-selection)
  - [Final Model](#final-model)
  - [Customer Segments](#customer-segments)
  - [Business Insights](#task-2-business-insights)
  - [Visualizations](#task-2-visualizations)
  - [Task 2 Repository](#task-2-repository)
- [Technology Stack](#technology-stack)
- [Overall Project Workflow](#overall-project-workflow)
- [Repository Structure](#repository-structure)
- [Completed Deliverables](#completed-deliverables)
- [Final Summary](#final-summary)

---

# Internship Overview

The internship focused on applying practical **data analytics and machine learning techniques** to structured datasets.

The completed work covers two primary areas:

1. **Sales Data Analysis**
2. **Customer Segmentation using K-Means Clustering**

The projects follow a data-driven workflow beginning with dataset inspection and preprocessing and progressing through exploratory analysis, visualization, analytical modeling, interpretation, and business recommendations.

---

# Task 1 — Sales Data Analysis

## Task 1 Objective

The objective of Task 1 was to analyze sales data and extract meaningful insights related to sales performance, profitability, customers, products, regions, and discounts.

The analysis was performed using Python-based data analytics and visualization techniques.

---

## Task 1 Dataset

The project uses the **Superstore sales dataset**.

The dataset was inspected and prepared before performing exploratory and business-oriented analysis.

---

## Task 1 Analysis Performed

The analysis included:

- Data loading and inspection
- Data cleaning and preprocessing
- Exploratory Data Analysis
- Sales analysis
- Profitability analysis
- Customer segment analysis
- Category analysis
- Sub-category analysis
- Regional analysis
- Discount analysis
- Data visualization
- Business insight generation

---

## Task 1 Key Findings

The analysis examined business performance across multiple dimensions.

### Sales Performance

Sales trends were analyzed to understand overall business performance and changes over time.

### Profitability

Profit was analyzed alongside sales to identify areas of strong and weak financial performance.

### Customer Segments

Customer segments were compared to identify differences in sales and profitability.

### Categories

Product categories were analyzed to determine their contribution to overall sales and business performance.

### Sub-Categories

Sub-category performance was examined to identify particularly strong and weak product areas.

### Regions

Regional performance was analyzed to identify differences in sales and profitability across geographical areas.

### Discounts

The relationship between discounts and profit was investigated to understand the impact of discounting on profitability.

---

## Task 1 Visualizations

The project includes visualizations covering:

- Sales trends
- Profitability
- Customer segments
- Categories
- Sub-categories
- Regional performance
- Discount analysis

The generated visualizations are included with the Task 1 project files.

---

## Task 1 Repository

**Project Directory:**

`Task-1-Sales-Data-Analysis/`

The directory contains the relevant dataset, Jupyter Notebook, and generated analysis outputs.

[View Task 1 Project](https://github.com/pathakpk7/IAIP/tree/main/Task-1-Sales-Data-Analysis)

---

# Task 2 — Customer Segmentation

## Task 2 Objective

The objective of Task 2 was to identify meaningful customer groups based on demographic characteristics and purchasing behavior using the **K-Means clustering algorithm**.

The resulting customer segments were then interpreted to develop potential business and marketing strategies.

---

## Task 2 Dataset

The project uses the **Mall Customer Segmentation Dataset**.

The dataset contains **200 customer records** and the following attributes:

| Column | Description |
|---|---|
| `CustomerID` | Unique customer identifier |
| `Genre` | Customer gender |
| `Age` | Customer age |
| `Annual Income (k$)` | Annual income in thousands of dollars |
| `Spending Score (1-100)` | Customer spending score |

---

## Features Used

The final clustering model uses three numerical features:

- **Age**
- **Annual Income (k$)**
- **Spending Score (1-100)**

`CustomerID` was excluded from clustering because it is an identifier.

`Genre` was not directly used in the standard K-Means distance calculation because it is categorical.

---

# Task 2 — Analytical Workflow

The customer segmentation project followed this workflow:

```text
Dataset
   ↓
Data Inspection
   ↓
Data Quality Check
   ↓
Exploratory Data Analysis
   ↓
Feature Selection
   ↓
Feature Scaling
   ↓
Elbow Method
   ↓
Silhouette Score
   ↓
K-Means Clustering
   ↓
Cluster Profiling
   ↓
Business Insights
   ↓
Recommendations