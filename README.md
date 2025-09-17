# ordinal-models-cub-pom

# Analysis of Ordinal Ratings using CUB and Proportional Odds Models  

**Author:** Julia Anglada Lomaeva  
**Date:** July 17, 2025  


- Dataset: survey ratings (1–10 scale)
- Target variable: Writing
- Methods: CUB (in R), Proportional Odds Model (in Python)
- Goal: Compare model adequacy and interpret ordinal responses


## 📌 Project Overview
This project focuses on **ordinal data modeling** using survey responses from the `relgoods` dataset.  
The target variable is **`Writing`**, which captures subjective evaluation on a 1-to-10 scale.  

The goal is to **compare two different modeling approaches**:  
- **CUB models** (Combination of Uniform and shifted Binomial) – capturing both uncertainty and latent feeling in ordinal ratings.  
- **Proportional Odds Model (POM)** – a classical cumulative logit model.  

## ⚙️ Methods
1. Exploratory analysis of ordinal ratings.  
2. CUB modeling (standard + shelter effect).  
3. Proportional Odds modeling with covariates.  
4. Model comparison via **BIC** and behavioral interpretation.  

## 📊 Results
- **CUB models** provide behavioral interpretation (uncertainty, feeling, shelter effect).  
- **POM** offers a parsimonious cumulative structure.  
- **BIC comparison** suggests that the POM explains the data better in this case, although the CUB with shelter effect reveals subgroup behavior.  

## 🚀 Key Takeaways
- Ordinal data requires models that **respect ordering without assuming equal distances**.  
- Combining behavioral models (CUB) with statistical ones (POM) allows both **explanation and prediction**.  
- Shelter effects highlight **hidden response patterns** (e.g., systematic choice of category 1).  

---
