# Predicting the Earthquake Magnitude Class in Muğla: Logistic Regression, PCA, Gradient Descent, Artificial Neural Network and Support Vector Machine 

> Muğla, located in southwestern Türkiye, lies within one of the country's most seismically active regions, making it a relevant area for studying earthquake magnitude patterns.

Logistic regression, PCA, gradient descent, artificial neural network
and support vector machine applied to 666 earthquakes recorded in Muğla
to predict whether an earthquake is strong (xm >= 5).

## Contents
- `report.Rmd`: R Markdown source (all code and text)
- `report.pdf`: rendered report
- `muglahw2.txt`: data set

## How to run
1. Put `muglahw2.txt` in the same folder as the `.Rmd` file.
2. Install the packages: caret, e1071, car, pROC, reshape2, ggplot2,
   ggthemes, ggpubr, patchwork, scales, factoextra, effects,
   knitr, kableExtra.
3. Knit `report.Rmd` to PDF (a LaTeX installation is needed).

## Methods
Logistic regression, logistic regression on principal components,
gradient descent, a 4-2 neural network and an RBF-kernel SVM,
compared with accuracy, specificity, sensitivity and AUC.

## Notes
- Only 35 of 666 earthquakes are strong (5.3%).
- The response is defined from `xm`, so a second analysis without
  `xm` is included.
