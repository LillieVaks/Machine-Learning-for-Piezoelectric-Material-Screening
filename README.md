# PiezoPower

**Lillie Vaks** · New Jersey Institute of Technology · December 22, 2026  
[**ENGR 301 — Final Research Report**](PiezoPower_Final_Report.txt) · [Candidate screening](#candidate-screening) · [Exploratory Data Analysis](#exploratory-data-analysis) · [Electrical power comparison](#electrical-power-comparison) · [Next experiment](#next-experiment)

## Project summary

Inspired by energy-harvesting infrastructure overseas, my initial research explored whether piezoelectricity could be harnessed in an environmentally sustainable and economically viable manner. 

**Develop models to predict the piezoelectric charge response as a function of material composition using machine learning techniques with the aim of aiding researchers, engineers, and developers in identifying materials that may be of interest for energy harvesting applications.**

For exploratory material screening, the objective is to recover **at least 80%** of materials exceeding 400 pC/N while investigating **no more than 50%** of the candidates. This prioritizes retaining promising materials while reducing the computational screening workload.

## Candidate screening

> Ridge recovered approximately **89.5%** of exceptional materials at a 50% screening budget, supporting its potential as a preliminary ranking tool (Figure 9, T14).

![Candidate screening](https://github.com/user-attachments/assets/dd76de48-7721-4b16-9722-a699726b59ba)

**F09** — Candidate screening: evaluates the recovery of promising materials within a limited screening budget.

<details>
<summary><strong>T14 — Candidate screening and recovery efficiency</strong></summary>

| model | budget | selected incl ties | expected hits | recall | precision |
|---|---:|---:|---:|---:|---:|
| Median | 0.5 | 159 | 9.53 | 0.50158 | 0.059937 |
| Ridge | 0.5 | 159 | 17 | 0.89474 | 0.10692 |
| Lasso | 0.5 | 159 | 17 | 0.89474 | 0.10692 |
| KNN | 0.5 | 159 | 18 | 0.94737 | 0.11321 |
| Random forest | 0.5 | 159 | 15 | 0.78947 | 0.09434 |
| RBF SVR | 0.5 | 159 | 14 | 0.73684 | 0.08805 |
| Linear SVR | 0.5 | 159 | 13 | 0.68421 | 0.081761 |

</details>

Note that 400 pC/N is chosen merely as an exploratory limit and does not necessarily translate into any practical requirement for the target energy harvesting application.

## Exploratory Data Analysis

Using the NIST JARVIS-DFT dataset, consisting of 4,809 material records and 63 features, I examined the relationships between chemical composition, crystal structure, and electrical, mechanical, and thermodynamic properties. 1,534 physically eligible labeled records were selected for modeling.

| ![Target distribution](https://github.com/user-attachments/assets/3c652ce9-9208-459c-84ec-1cfcd8b2da68) | ![Mechanical-property correlations](https://github.com/user-attachments/assets/fba0437f-6201-4b9a-9cfa-e49896eeff44) |
|---|---|
| **F01** — Target distribution: demonstrates skewness, motivating MAE and a median baseline. | **F02** — Mechanical-property correlations: identifies relationships that guide feature selection. |

Shear and bulk modulus were negatively associated with piezoelectric response, although additional mechanical features provided limited predictive improvement (Figure 2, T04).

<details>
<summary><strong>Predictor correlations</strong></summary>

![Predictor correlations](https://github.com/user-attachments/assets/7df96fed-3e10-48c7-b606-fe10ffcdd9a5)

**F12** — Predictor correlations: identifies feature redundancy, motivating regularization and PCA.

</details>

## Modeling, Results and Discussion

My initial investigation explored 19 model configurations. Subsequent research incorporated course concepts, including EDA, Ridge and Lasso regression, SVR, KNN, Random Forest, logistic regression, Naive Bayes, SVM classification, and PCA. Rather than pursuing the most accurate or complex model, I wanted to understand why certain approaches performed better and which material properties provided the most useful predictive information.

| ![Feature comparison](https://github.com/user-attachments/assets/1ad461a3-03a9-4c35-8e9d-59b42be66009) | ![Feature importance](https://github.com/user-attachments/assets/4af400b1-3ab3-4882-9e06-1e28d407f8d4) |
|---|---|
| **F04** — Feature comparison: evaluates whether additional material properties justify their computational cost. | **F11** — Feature importance: identifies material properties that influence model predictions. |

<details>
<summary><strong>Training and validation errors · Regularization paths · Principal component analysis</strong></summary>

![Training and validation errors](https://github.com/user-attachments/assets/ca51c7c6-9a6a-4655-a708-488b221b29db)

**F03** — Training and validation errors: evaluates overfitting and generalization.

| ![Regularization paths](https://github.com/user-attachments/assets/51125331-46d9-40fc-ae62-19f68ddc6647) | ![Principal component analysis](https://github.com/user-attachments/assets/94a56b9b-9ba7-4aa6-96d1-ad5b5cfaa8ca) |
|---|---|
| **F05** — Regularization paths: demonstrates how regularization affects coefficients and model complexity. | **F06** — Principal component analysis: evaluates dimensionality reduction and retained variance. |

</details>

### Extrapolation

Models were trained on 1,505 materials below 400 pC/N and tested on 19 exceptional materials ranging from 416.58 to 2,646.32 pC/N. The scarcity of exceptional materials limits confidence in extrapolation and motivates candidate screening rather than direct numerical prediction.

![Extrapolation](https://github.com/user-attachments/assets/ee10084e-1b2e-408f-8f9e-c8bb8bc9719a)

**F08** — Extrapolation: demonstrates the difficulty of predicting exceptionally high piezoelectric responses.

<details>
<summary><strong>Actual versus predicted values · Residual analysis</strong></summary>

| ![Actual versus predicted values](https://github.com/user-attachments/assets/5aa225d9-521e-49f6-aeaa-f66fa5f4626d) | ![Residual analysis](https://github.com/user-attachments/assets/78205dcc-6340-4dad-9092-34d2cccfca17) |
|---|---|
| **F13** — Actual versus predicted values: evaluates prediction accuracy and systematic deviations. | **F07** — Residual analysis: identifies prediction errors and limitations in model performance. |

</details>

## Electrical power comparison

Figure 10 and T17 demonstrate why the maximum piezoelectric charge coefficient alone is insufficient for selecting energy-harvesting materials. Under the same prescribed sinusoidal force, geometry and frequency, the hypothetical material with a charge coefficient of 400 pC/N produces approximately 7.10 µW, while the material with a lower coefficient of 180 pC/N produces approximately 19.16 µW because of its lower permittivity.

| ![Electrical equivalent circuit](https://github.com/user-attachments/assets/137800cd-1d73-4be8-8ad6-8b03b15cd851) | ![Electrical power comparison](https://github.com/user-attachments/assets/e587b50a-66bc-4f46-aaba-f3705f0ed516) |
|---|---|
| **F14** — Electrical equivalent circuit: connects material properties to practical energy-harvesting considerations. | **F10** — Electrical power comparison: demonstrates why charge coefficients alone are insufficient for material selection. |

The result demonstrates that material rankings can change when electrical properties are considered. It does not imply that a lower charge coefficient always produces greater power. The calculation assumes an ideal current source, capacitive behavior and matched resistive loading. Mechanical losses, dielectric losses, rectification, fatigue and actual vibration conditions are not included.

## Supplementary CNN and Physics-Based Investigation

![Directional compliance maps](https://github.com/user-attachments/assets/2400329d-983f-4ad4-b0b8-69bde59f9fa9)

**F15** — Directional compliance maps: visualizes mechanical anisotropy and the structured inputs used by the CNN.

![CNN model comparison](https://github.com/user-attachments/assets/4efe11d8-f508-404f-90c9-a08e3da574ad)

**F16** — CNN model comparison: evaluates whether directional information and convolutional layers improve predictive accuracy relative to conventional regression.

We find that none of the CNN methods give significant improvements over the RBF based SVR methods (CV MAE values of 20.83, 20.73, 20.85 and 23.64 pC/N respectively). The materials used for this investigation were different from those used in T05, so it is not meaningful to compare the results presented here with those in T05.

## Conclusions and Future Work

The research demonstrates that machine learning can support preliminary piezoelectric material screening, but its ability to predict exceptional responses remains limited. Since the properties in the dataset are not experimental measurements, it would be important to provide experimental validation to confirm that the predicted levels of piezoelectric response lead to actual useful levels of electricity generation under operating conditions.

### Next experiment

The next experiment would compare RBF SVR and Ridge regression to a crystal graph neural network using verified crystal structures with composition-consistent validation sets.

[**ENGR 301 — Final Research Report**](PiezoPower_Final_Report.txt)
