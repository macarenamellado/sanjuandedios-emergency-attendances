# sanjuandedios-emergency-attendances

This repository contains the HTML files documenting the statistical analyses of attendances at the Adult Emergency Department of San Juan de Dios Hospital in Santiago, Chile, between 2017 and 2024.

The study examines temporal patterns in emergency department attendances and their association with the number of physicians working during each study period. The analyses include overall attendances, triage categories, and day and night shifts.

## Repository contents

The repository includes four HTML files:

**Physician counts** 
Describes the procedure used to count emergency physicians, neurologists, on-call surgeons, and on-call general practitioners.
  [View HTML](https://macarenamellado.github.io/sanjuandedios-emergency-attendances/Count_physicians.html)

**Overall and shift-specific models** 
Contains the code used to fit statistical models for total attendances and attendances during day and night shifts.

 [View HTML](https://macarenamellado.github.io/sanjuandedios-emergency-attendances/attendances_overall_shifts.html)

**Triage-specific models** 
Contains the code used to fit statistical models for each of the five triage categories.

 [View HTML](https://macarenamellado.github.io/sanjuandedios-emergency-attendances/attendances_triage.html)

**Statistical analysis report**
Presents model coefficients and their confidence intervals, as well as reconstructed fitted curves based on the selected models, together with the observed data for each group analysed. It also reports AIC values and, where applicable, phi and theta parameters or variance structures. Additionally, it includes ACF and PACF results, the Box–Ljung test for assessing residual independence, and normality assessments using Q-Q plots and the Shapiro–Wilk test.

 [View HTML](https://macarenamellado.github.io/sanjuandedios-emergency-attendances/Results_attendances_models.html)

## Data availability

The administrative data used in this study are not included in this repository due to confidentiality and ethical considerations.

## Software

The analyses were conducted using RStudio.

 
