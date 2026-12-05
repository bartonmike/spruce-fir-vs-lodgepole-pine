What Separates Spruce/Fir from Lodgepole Pine?

Explaining and predicting forest cover type in the Roosevelt National Forest, Colorado

Mike Barton · ST 518 / ST 595 final project

Forest managers have to decide where to spend limited time and money on wildfire prevention, and different tree species may need different treatment. Knowing what grows where usually takes slow, expensive field surveys, while terrain data is already available everywhere. This project asks whether a few easy-to-measure terrain values can explain and predict whether a 30 m × 30 m section of forest is Spruce/Fir or Lodgepole Pine, the two cover types that make up 85% of the area studied.

Questions
Explain: Do geographic and hydrologic features (elevation, slope, aspect, distance to water and roads, wilderness area) play a part in whether a section is Spruce/Fir or Lodgepole Pine, and how large are those effects?
Predict: How accurately can a few measured values predict which of the two a section holds, on data the model has never seen?
Key findings
Elevation dominates. Each additional 100 m of elevation multiplies the odds of Spruce/Fir by about 2.4 (95% CI 2.29 to 2.46).
Aspect and water matter too. North-facing slopes favor Spruce/Fir (odds ratio 1.64 vs east- or west-facing, about 2.7 vs south-facing), and every 100 m farther from water multiplies the odds by 0.79.
A simple tree predicts well. An eight-leaf classification tree is wrong 24.7% of the time on held-out data, against 42.8% for always guessing the more common type. A logistic regression with the same variables reaches 23.8%; a 61-leaf tree reaches 20%, at the cost of being hard to read.
The simple tree holds up on new ground; a random forest doesn't. In a companion analysis, a random forest scored 3.3% error on a random split but did worse than guessing when tested on a wilderness area it had never seen, because distances to roads and fire points let it memorize location. The tree stayed near 27%.
Data

The Covertype data set (Blackard, 1998) from the UCI Machine Learning Repository, built from US Geological Survey and US Forest Service data. It covers four wilderness areas (Rawah, Neota, Comanche Peak and Cache la Poudre) divided into 581,012 sections of 30 m × 30 m, with 12 variables each: 10 measured values (elevation, aspect, slope, horizontal and vertical distance to water, distance to roads and to fire ignition points, and hillshade at 9am, noon and 3pm) plus soil type and wilderness area, stored as 54 columns. Each section is labeled with one of seven cover types.

The data file is not included in this repository. The code reads a file named covtype.csv with a header row, in the project folder. The UCI download contains covtype.data.gz without column names; the same data with a header row is distributed as covtype.csv in the Forest Cover Type Dataset on Kaggle. Either works if the columns are named as the code expects (Elevation, Wilderness_Area1, Soil_Type1, …, Cover_Type).

Methods
Question 1: Binomial logistic regression on a random sample of 10,000 sections from the three wilderness areas that contain both cover types. Aspect is split into northness and eastness, and variables are rescaled so odds ratios are in useful units. Three candidate models are compared by likelihood-ratio tests and AIC, with variance inflation factors to check overlapping predictors. Fit is checked with binned residual plots, and a fourth model that lets curved effects bend tests whether the curves change the conclusions.
Question 2: Classification trees at three tolerances and a logistic regression classifier, trained on a 75% random split and scored on the remaining 25% by error rate and AUC.
Companion analysis: A random forest (ranger) with diagnostics, and a leave-one-wilderness-area-out test of both the forest and the tree.
Repository contents
File	What it is
ST595_ST518_Final_Project.qmd	The full report: data preparation, both analyses, figures and text. Every number in the text is computed when the report renders.
ranger_analysis.qmd	Companion random forest analysis with diagnostic tables and figures, saved to ranger_output/.
README.md	This file.
How to reproduce
Install R and Quarto. The report renders to PDF, so Quarto also needs a LaTeX installation (quarto install tinytex).
Install the R packages:
r
install.packages(c("tidyverse", "MASS", "tree", "pROC", "knitr",
                   "kableExtra", "car", "ranger"))
Put covtype.csv in the project folder (see Data above).
Render:
bash
quarto render ST595_ST518_Final_Project.qmd
quarto render ranger_analysis.qmd

The random forest analysis takes several minutes and a few GB of memory on the full data. Lower n_trees or set run_loao: false in its header to make it faster.

Limitations
Neighboring sections share climate and soil, so they are not independent, and the confidence intervals are probably somewhat too narrow.
Some effects are not straight-line on the log-odds scale (distance to water, distance to roads and, to a lesser extent, elevation), so their odds ratios are averages across each variable's range.
Only two of the seven cover types are modeled; the other five cover about 15% of the area.
Cache la Poudre has no Spruce/Fir at all and is excluded from the Question 1 model.
Future directions
Cross-validation for tuning, including folds that leave out a whole wilderness area.
k-nearest neighbors and a multilayer perceptron for prediction.
A generalized linear mixed model with a random effect for soil type, and smooth terms (a GAM) for the curved effects.
Multinomial logistic regression to explain all seven cover types.
Reference

Blackard, J. (1998). Covertype [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C50K5N
