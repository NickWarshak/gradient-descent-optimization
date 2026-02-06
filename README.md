---
title: "Algorithmic Optimization: Manual Gradient Descent"
date: 2026-02-05
draft: false
description: "A deep dive into machine learning foundations by implementing Linear and Polynomial Regression from scratch."
tags: ["Python", "Data Science", "Algorithms", "Optimization"]
showToc: true
weight: 30
---

### Project Overview
Developed a custom optimization engine to solve regression problems without the use of high-level machine learning libraries. This project focuses on the mathematical implementation of **Stochastic Gradient Descent (SGD)** and its application to both linear and non-linear datasets.

---

### Technical Highlights
* **Mathematical Implementation:** Manually coded the weight update rules and cost functions (MSE) to demonstrate a ground-up understanding of optimization.
* **Polynomial Expansion:** Implemented feature engineering to transform linear models into polynomial ones, allowing for the modeling of complex, non-linear data patterns.
* **Convergence Visualization:** Built iterative plotting tools using **Matplotlib** to visualize the "Line of Best Fit" evolving in real-time as the algorithm minimizes error.

---

### Key Takeaway
By bypassing libraries like `scikit-learn` for the core logic, I gained deep proficiency in **Hyperparameter Tuning**—specifically finding the optimal balance between the *Learning Rate* ($\alpha$) and the number of *Epochs* to prevent model divergence.

[View the Analysis on GitHub](https://github.com/NickWarshak/gradient-descent-optimization)