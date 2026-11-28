<div align="center">

# 🧭 Biplot & Correspondence Analysis in R
**Practicum Documentation — Applied Multivariate Analysis (Analisis Peubah Ganda)**

[![R](https://img.shields.io/badge/Language-R_4.x-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![RStudio](https://img.shields.io/badge/IDE-RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white)](https://posit.co/)
[![Institution](https://img.shields.io/badge/Institution-Politeknik_Statistika_STIS-003366?style=for-the-badge)](https://stis.ac.id/)
[![Live Demo](https://img.shields.io/badge/RPubs-Praktikum_10_APG-8A2BE2?style=for-the-badge)](https://rpubs.com/Huda12/praktikum10apg)

---

**Compiled by:** **Qorinul Huda**  
*Lecturer Practicum Assistant (Asisten Praktikum Dosen)*  
**Politeknik Statistika STIS 2022 - 2023, Jakarta**

</div>

---

## 📌 Overview

This repository contains the practicum documentation, R scripts, and reproducible analytical workflow for **Biplot Analysis** and **Correspondence Analysis (CA)** under the **Applied Multivariate Analysis (*Analisis Peubah Ganda*)** course at **Politeknik Statistika STIS, Jakarta**.

The module covers two complementary multivariate visualization and dimension-reduction techniques:
1. **Biplot Analysis:** Jointly displays observations (rows) and continuous variables (columns) in a low-dimensional subspace via Singular Value Decomposition (SVD) or Principal Component Analysis (PCA) to inspect variable correlations, variances, and observation profiles.
2. **Correspondence Analysis (CA):** Maps row and column categories of contingency tables onto a shared low-dimensional perceptual space using chi-square distances to reveal associations between categorical variables.

> 🔗 **Live Practicum Demo & Rendered Report:**  
> View the interactive report on RPubs: **[Praktikum 10 APG — Biplot & Correspondence Analysis](https://rpubs.com/Huda12/praktikum10apg)**

---

## 🎯 Learning Objectives

By completing this practicum module, students and researchers will be able to:

1. **Construct & Interpret Biplots:** Map both sample units and quantitative variables simultaneously, reading vector lengths (variance/standard deviation), angles between vectors (correlations), and projections onto variable axes.
2. **Formulate Correspondence Analysis:** Transform raw contingency tables into correspondence matrices, row/column profiles, expected frequencies, and standardized residuals.
3. **Evaluate Inertia & Chi-Square Association:** Assess total inertia ($\text{Inertia} = \chi^2 / n$), eigenvalue contributions, and cumulative explained inertia across dimensions.
4. **Visualize Joint Category Spaces:** Build clear 2D symmetric and asymmetric plots for row and column categories in R.
5. **Synthesize Multivariate Insights:** Translate biplot geometry and correspondence maps into clear statistical and policy interpretations.

---

asymmetric map
└── README.md                       # Repository documentation
