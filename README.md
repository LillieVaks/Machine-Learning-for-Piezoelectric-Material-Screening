# PiezoPower

[**ENGR 301 — Final Research Report**](PiezoPower_Final_Report.txt)  
Lillie Vaks · New Jersey Institute of Technology · December 22, 2026

## Project summary

Inspired by energy-harvesting infrastructure overseas, my initial research explored whether piezoelectricity could be harnessed in an environmentally sustainable and economically viable manner.

Using the NIST JARVIS-DFT dataset, consisting of 4,809 material records and 63 features, I examined the relationships between chemical composition, crystal structure, and electrical, mechanical, and thermodynamic properties. 1,534 physically eligible labeled records were selected for modeling.

My initial investigation explored 19 model configurations. Subsequent research incorporated course concepts, including EDA, Ridge and Lasso regression, SVR, KNN, Random Forest, logistic regression, Naive Bayes, SVM classification, and PCA. Rather than pursuing the most accurate or complex model, I wanted to understand why certain approaches performed better and which material properties provided the most useful predictive information.

## Conclusions and Future Work

My initial question evolved from the potential of harvesting energy to whether models can prioritize materials. The research demonstrates that machine learning can support preliminary piezoelectric material screening, but its ability to predict exceptional responses remains limited.

1. RBF SVR improved typical prediction accuracy relative to the median baseline (T05).
2. Shear and bulk modulus were negatively associated with piezoelectric response, although additional mechanical features provided limited predictive improvement (Figure 2, T04).
3. Ridge recovered approximately 89.5% of exceptional materials at a 50% screening budget, supporting its potential as a preliminary ranking tool (Figure 9, T14).

These findings suggest that machine learning may be more useful for prioritizing promising materials than accurately predicting exceptionally high piezoelectric responses.
