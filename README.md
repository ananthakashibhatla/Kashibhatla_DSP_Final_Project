# Data Science Programming Final Project: UCI Cleveland Heart Disease Dataset

**Name:** Ananth Kashibhatla

**Professor:** Professor Nancy Binowski 

**Date:** 17 December 2026

## Project Overview

The purpose of this project was to perform all the exploratory data analysis skills we 
learned throughout the semester with the UCI Cleveland Heart Disease dataset. I personally
chose this project in regards to heart disease because my family member suffers with heart 
disease and I thought it would be an excellent project idea to pursue in regards to seeing how
prevalent heart disease is from a data science standpoint.

In this project, I used my data science
skills to identify various patient demographics such as age and gender, overall heart disease prevalence
distribution, exercise-induced angina, chest pain types as well as resting ECG results.

## Dataset

UCI Heart Disease Cleveland Dataset

## Potential Client

My hope for this project is that future non-profit agencies and local community centers can
use this work from a public health epidemiological standpoint, namely primary prevention efforts 
aimed to education and preventive efforts overall, outreach and robust awareness. 

## 5 EDA Questions Answered

What is the distribution of age and gender in this dataset of those who have heart disease and not?

What is the distribution of the patients who have heart disease and not?

What is the distribution of patients who have exercise-induced angina than not?

What is the distribution of a given chest-pain type that appears more often? How about less often?

What is the distribution of resting ECG category that appears more often? How about less often?

## Tools used

- Python, Pandas, Matplotlib, Jupyter Notebook, VS Code

## Data Cleaning and Preprocessing

Although the original dataset contained approximately 303 patient records and 
14 columns. After performing EDA in the milestone #3 iteration, I found six missing 
values shown across two columns and subsequently removed them from my dataset. I also 
renamed my columns with the full nomenclature instead of the confusing abbreviations for 
the layperson's understanding and purposes. I kept valid zero values while also investigating 
the prevalence of duplicate records, to which none were found. After all this was done, I created
a new cleaned dataset which now contains 303 patient records and 12 columns. 

## Final Findings and Conclusion

1. Patients with an age average of 56.63 had heart dieasese compared to patients with an age average of 52.59 without heart disease.
   Those who had the heart disease, 114 male and 25 female.

2. 139 patients had heart disease whereas 164 patients did not have heart disease.

3. 99 patients had exercise-induced angina versus 204 patients did not have exercise-induced angina

4. Most common category for chest pain distribution was asymptomatic (144 patients). Least common category for chest pain distribution
   was typical angina (23 patients)

5. Most common category for Resting ECG Distribution was 151 patients. Least common category for
    resting ECG Distribution was 4 patients with ST-T abnormality.

## Final Project Files 
1. **heart_disease.csv** - Original, raw UCI Heart Disease Cleveland dataset(uncleaned version)
2. **heart_disease_cleaned.csv** - Cleaned, preprocessed UCI Heart Disease Cleveland dataset
3. **Kashibhatla_Milestone#2.ipynb** - Jupyter notebook containing milestone #2 iteration
4. **Kashibhatla_Milestone#3.ipynb** - Jupyter notebook containing milestone #3 iteration
5. **Kashibhatla_Milestone#4.ipynb** - Jupyter notebook containing milestone #4 iteration
6. **Kashibhatla_Final_Milestone.ipynb** - Jupyter notebook containing the full project iteration cycle
7. **One_Page_Summary.doc** - One page summary providing full project summary and details
8. **Data Science Programming Final Project.xppt** - Powerpoint presentation of the full project
9. **Final_Project.mp4** - Full presentation mp4 file presenting full project iteration/life cycle
