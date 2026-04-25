# MSCS 634 Deliverable 4 – Association Rule Mining

## Overview  
In this project, I worked on association rule mining using the Online 
Retail dataset. The main goal was to find meaningful patterns in customer 
purchasing behavior using Apriori and FP-Growth algorithms.  

In my view, this analysis helps understand which products are frequently 
bought together, which can be useful for market basket analysis, product 
recommendations, and business decision-making.

---

## Dataset  
- Dataset: Online Retail Dataset  
- Filter applied: United Kingdom transactions only  
- Reduced to Top 100 most frequent products for efficiency  

---

## Data Preprocessing  

- Removed missing or irrelevant values  
- Filtered dataset for United Kingdom transactions  
- Selected top 100 products based on frequency  
- Created a basket matrix:
  - Rows → Invoice (transactions)  
  - Columns → Products  
- Converted quantities into binary values (1 = purchased, 0 = not 
purchased)  

---

## Methodology  

### 1. Apriori Algorithm  
- Generated frequent itemsets based on minimum support  
- Identified commonly purchased product combinations  

### 2. FP-Growth Algorithm  
- Used a tree-based approach for efficiency  
- Faster than Apriori for large datasets  

### 3. Association Rules  
Generated rules using:
- Support → Frequency of item combinations  
- Confidence → Likelihood of purchasing item B given item A  
- Lift → Strength of association between items  

---

## Results  

- FP-Growth Execution Time: ~6.48 seconds  
- Number of Frequent Itemsets: 1081  

### Sample Frequent Itemsets  
- WHITE HANGING HEART T-LIGHT HOLDER  
- REGENCY CAKESTAND 3 TIER  
- STRAWBERRY CERAMIC TRINKET BOX  

### Association Rules Generated  
- Apriori Rules: 493  
- FP-Growth Rules: 493  

Both algorithms produced the same number of rules, but FP-Growth performed 
faster and more efficiently.

---

## ️ How to Run  

### 1. Clone the repository:
- git clone <your-repo-link>

### 2. Navigate to the folder:
- cd MSCS-634-Deliverable-4

### 3. Install dependencies:
- pip install pandas numpy mlxtend

### 4. Run the notebook:
- jupyter notebook

---

## Key Insights  

- Certain products are frequently purchased together  
- FP-Growth is more efficient than Apriori  
- Association rules can help in:
  - Product recommendations  
  - Market basket analysis  
  - Sales optimization  

---

## Conclusion  

This project demonstrates how association rule mining can extract useful insights from retail data. FP-Growth proved to be faster and more scalable, while Apriori provided a clear understanding of 
the process.

---

## References  

- Han, J., Pei, J., & Kamber, M. (2011). Data Mining: Concepts and Techniques  
- Mlxtend Documentation: https://rasbt.github.io/mlxtend/  
- UCI Machine Learning Repository: Online Retail Dataset  

---

## Author  

Nischal Tiwari 
