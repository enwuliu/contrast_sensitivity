# Contrast Sensitivity and Hip Fracture in Older Women

All R code for investigating the association between baseline contrast sensitivity and subsequent hip fracture in the Study of Osteoporotic Fractures (SOF).

## Study overview

The SOF cohort included 9,704 community-dwelling women aged 65 years or older. Participants were followed for up to approximately 20 years.

This project examines whether baseline contrast sensitivity is associated with hip fracture risk.

## Exposure and outcome

The primary exposure is baseline binocular contrast sensitivity, measured using the Vistech VCTS 6500. Hazard ratios for the overall contrast sensitivity score are expressed per 10-point increase.

The primary outcome is the first hip fracture during follow-up. Death is considered a competing event in competing-risk analyses.

Exploratory analyses examine low- and high-spatial-frequency contrast sensitivity components.

## Analyses

The analysis workflow covers:

- Descriptive statistics and assessment of missing data.
- Cox proportional hazards regression.
- Assessment of the proportional hazards assumption using Schoenfeld residuals.
- Piecewise Cox models for follow-up before and after 10 years.
- Stratification and time-varying coefficients to address nonproportional hazards.
- Restricted cubic spline analyses.
- Fine–Gray competing-risk regression.
- Multiple imputation sensitivity analyses.
- Exploratory subgroup, interaction, and spatial-frequency component analyses.

## Software requirements

Analyses were conducted in R. Required packages are specified in the individual scripts.

## Running the code

1. Download or clone this repository.
2. Obtain authorised access to the required SOF data.
3. Update the input and output paths in the scripts.
4. Install the required R packages.
5. Run data preparation before running the statistical analyses and generating tables and figures.

## Data availability

Participant-level SOF data are not distributed with this repository. Access to the underlying data is subject to the applicable study permissions and data-use requirements.

The scripts require the appropriate source data and variable definitions.

