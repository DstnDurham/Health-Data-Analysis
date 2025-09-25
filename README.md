# Healthcare Data Cleaning and Analysis
## Project Overview
Messy healthcare data is a common challenge across hospitals, clinics, and insurance systems. It often includes missing values, inconsistent formats, duplicate records, and unstructured entries from various sources like patient intake forms, lab results, and billing systems. These inconsistencies can obscure critical insights and hinder decision-making. To address this, MySQL serves as a robust tool for data cleaning and transformation. Through SQL queries, healthcare datasets can be normalized, deduplicated, and structured into relational formats that support reliable analysis. Common tasks include removing null entries, standardizing date formats, and joining fragmented tables to create unified patient profiles.

Power BI complements this process by transforming cleaned data into interactive dashboards and visualizations. These visuals help uncover trends in patient outcomes, resource utilization, and treatment efficacy. By combining MySQL’s data wrangling capabilities with Power BI’s visualization power, healthcare organizations can turn chaotic data into actionable intelligence.

## Objective
This project aims to transform a messy, unstructured dataset into a clean, analyzable format and uncover meaningful trends through visual exploration. The primary goal is to demonstrate how effective data cleaning and visualization techniques can reveal insights that are otherwise hidden in raw data.

### Questions to Answer:
* Which city has the highest number of admissions?
* Are patients with higher education levels more likely to have better health conditions?
* Do patients with excellent health have significantly higher salaries and credit scores than those with chronic or poor health?
* Is there a seasonal pattern in the dates of admission?
* What is the average credit score for each health condition category?

## Analysis

### Exploratory Analysis
This dataset contains 1,599 records and 12 columns, each representing key attributes related to individual healthcare profiles. It is designed to support analysis in areas such as patient demographics, socioeconomic status, and medical history.

    ID: A unique identifier assigned to each individual record.
    
    Name: The full name of the patient.
    
    Age: The patient's age.

    Gender: The patient's gender (e.g., Male, Female).
    
    City: The city where the patient resides.
    
    Blood Type: The patient's blood group (e.g., A+, O−).
    
    Education: The highest level of education attained by the patient.
    
    Employment Status: Indicates whether the patient is employed, unemployed, retired, etc.
    
    Salary: The patient's income, usually measured annually.
    
    Health Condition: A summary or classification of the patient's current health status.
    
    Credit Score: A numerical rating of the patient's financial creditworthiness.
    
    Date of Admission: The date the patient was admitted to the healthcare facility.


## Data Cleaning 
It is essential to prepare the data to ensure accurate and meaningful results. Before any charts, dashboards, or reports can be created, raw data must be carefully cleaned, structured, and validated to eliminate inconsistencies, fill in missing values, and ensure uniform formats across datasets. Without proper preparation, visualizations may misrepresent the underlying data, leading to flawed interpretations and potentially costly decisions.

```
DESCRIBE healthcare;
 ```
<img width="326" height="214" alt="image" src="https://github.com/user-attachments/assets/73f1cd4e-5567-4add-9471-424c66af4e76" />

### Column Renaming
Many of the column names include spaces, which is not suitable for SQL querying. Renaming columns with spaces improves query readability, avoids syntax issues, and ensures compatibility across tools.

```
ALTER table healthcare 
RENAME COLUMN `Blood Type` TO Blood_Type,
RENAME COLUMN `Employment Status` TO Employment_Status,
RENAME COLUMN `Health Condition` TO Health_Condition,
RENAME COLUMN `Credit Score` TO Credit_Score,
RENAME COLUMN `Date of Admission` TO Admission_Date;
```
<img width="328" height="212" alt="image" src="https://github.com/user-attachments/assets/ac82f3b1-463e-41ba-b41a-1ee94530bc75" />

### Removing Duplicates
The dataset began with 1,599 records. A duplicate check identified three entries with IDs 8937, 4870, and 6223. These were removed, reducing the total to 1,596 records and ensuring the dataset is clean and suitable for analysis.

```
SELECT
    id,
    name,
    age,
    gender,
    city,
    blood_type,
    education,
    employment_status,
    salary, health_condition,
    credit_score,
    admission_date,
    count(*) 
FROM healthcare
GROUP BY
    id,
    name,
    age,
    gender,
    city,
    blood_type,
    education,
    employment_status,
    salary, health_condition,
    credit_score,
    admission_date,
    count(*) 
HAVING COUNT(*) > 1;
```
<img width="1031" height="73" alt="image" src="https://github.com/user-attachments/assets/1561ca32-94b4-494c-a9ff-3964793ed260" />

```
CREATE TABLE healthcare_clean AS
SELECT DISTINCT * FROM healthcare;

DROP TABLE healthcare;

RENAME TABLE healthcare_clean TO healthcare;
```
#### Confirm Duplicate Removal
```
SELECT COUNT(*)
FROM healthcare
```
<img width="105" height="49" alt="image" src="https://github.com/user-attachments/assets/7f41e2c7-4936-4e05-be59-75c2e87672a9" />

### Standardizing Formats

### Handling Missing Data
### Correcting Inaccuracies



