# Healthcare Data Cleaning and Analysis
## Project Overview
Messy healthcare data is a common challenge across hospitals, clinics, and insurance systems. It often includes missing values, inconsistent formats, duplicate records, and unstructured entries from various sources like patient intake forms, lab results, and billing systems. These inconsistencies can obscure critical insights and hinder decision-making. To address this, MySQL serves as a robust tool for data cleaning and transformation. Through SQL queries, healthcare datasets can be normalized, deduplicated, and structured into relational formats that support reliable analysis. Common tasks include removing null entries, standardizing date formats, and joining fragmented tables to create unified patient profiles.

Power BI complements this process by transforming cleaned data into interactive dashboards and visualizations. These visuals help uncover trends in patient outcomes, resource utilization, and treatment efficacy. By combining MySQL’s data wrangling capabilities with Power BI’s visualization power, healthcare organizations can turn chaotic data into actionable intelligence.

## Objective
This project aims to transform a messy, unstructured dataset into a clean, analyzable format and uncover meaningful trends through visual exploration. The primary goal is to demonstrate how effective data cleaning and visualization techniques can reveal insights that are otherwise hidden in raw data.

This dataset can be found [here](https://drive.google.com/drive/folders/1aoBtgRRWoZGvuhF5G7UVUpYV0nRrMhIG)

### Questions to Answer:
* Which city has the highest number of admissions?
* Are patients with higher education levels more likely to have better health conditions?
* Do patients with excellent health have significantly higher salaries and credit scores than those with chronic or poor health?
* Is there a seasonal pattern in the dates of admission?
* What is the average credit score for each health condition category?

An interactive Power BI dashboard can be downloaded [here](https://app.powerbi.com/links/NGLpX0I8CA?ctid=704ce3d6-a4bf-4e09-8516-d52840c9f7a9&pbi_source=linkShare)
<img width="1955" height="1130" alt="image" src="https://github.com/user-attachments/assets/1069d217-6b7c-4396-b546-3b6a1cb1789f" />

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

<img width="427" height="291" alt="image" src="https://github.com/user-attachments/assets/f2b24884-8abb-408c-95ad-8ae829f65323" />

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
<img width="433" height="287" alt="image" src="https://github.com/user-attachments/assets/33d73422-ff92-4df9-b9bc-c4f28361e1ad" />


### Removing Duplicates
The dataset began with 1,599 records. A duplicate check identified three entries with IDs 8937, 4870, and 6223. These were removed, reducing the total to 1,596 records and ensuring the dataset is clean and suitable for analysis. The Health Condition column contains a duplicate entry, where "Excellent" appears twice, once as a standard label and once with added punctuation: "Excellent (?!)". This was standardized my renaming the value to "Excellent".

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
    admission_date 
HAVING COUNT(*) > 1;
```
<img width="1351" height="102" alt="image" src="https://github.com/user-attachments/assets/6edf8eb7-4abb-4cb0-be4f-66bbb12a60c3" />


```
CREATE TABLE healthcare_clean AS
SELECT DISTINCT * FROM healthcare;

DROP TABLE healthcare;

RENAME TABLE healthcare_clean TO healthcare;
```
#### Confirm Duplicate Removal
```
SELECT COUNT(*)
FROM healthcare;
```
<img width="85" height="58" alt="image" src="https://github.com/user-attachments/assets/d067d417-5d18-4523-9e5c-28559e1b6002" />


```
UPDATE healthcare
SET Health_Condition = 'Excellent' WHERE Health_Condition = 'Excellent (?!)';
```
 
### Handling Missing Data
This dataset contains numerous blank values that are not labled as NULL. Before manipulating any values, an initial count was performed to count the amount of blank values in each column.
```
SELECT SUM(CASE WHEN ID  = '' THEN 1 ELSE 0 END) AS ID_NULLS,
 SUM(CASE WHEN Name  = '' THEN 1 ELSE 0 END) AS Name_NULLS,
 SUM(CASE WHEN Age  = '' THEN 1 ELSE 0 END) AS Age_NULLS,
 SUM(CASE WHEN Gender  = '' THEN 1 ELSE 0 END) AS Gender_NULLS,
 SUM(CASE WHEN City  = '' THEN 1 ELSE 0 END) AS City_NULLS,
 SUM(CASE WHEN Blood_Type  = '' THEN 1 ELSE 0 END) AS Blood_NULLS,
 SUM(CASE WHEN Education  = '' THEN 1 ELSE 0 END) AS Education_NULLS,
 SUM(CASE WHEN Employment_Status  = '' THEN 1 ELSE 0 END) AS Employment_NULLS,
 SUM(CASE WHEN Salary  = '' THEN 1 ELSE 0 END) AS Salary_NULLS,
 SUM(CASE WHEN Health_Condition  = '' THEN 1 ELSE 0 END) AS Health_NULLS,
 SUM(CASE WHEN Credit_Score  = '' THEN 1 ELSE 0 END) AS Credit_NULLS,
 SUM(CASE WHEN Admission_Date = '' THEN 1 ELSE 0 END) AS Date_Nulls
 FROM Healthcare 
```
#### Blank Counts
- Gender: 1,567
- Blood Type: 8
- Education: 209
- Health_Condition: 43
<img width="1242" height="67" alt="image" src="https://github.com/user-attachments/assets/d50f6a4f-b1ca-43e6-bd65-3bd03272a73b" />

These blank values were subsequently standardized and renamed to "Unknown" for consistency.

```
UPDATE healthcare
SET Gender = "Unknown" WHERE Gender = "";
SET Blood_Type = "Unknown" WHERE Blood_Type = "";
SET Education = "Unknown" WHERE Education = "";
SET Health_Condition = "Unknown" WHERE Health_Condition = "";
```

## Standardizing Formats

### Gender

The Gender column contains a mixture of "F", "M", "Male", "Female", and "" in the gender column. The data was standardized to "F", "M", and "Unknown" for reliability.

```
UPDATE healthcare
SET Gender = "M" WHERE Gender = "Male";
SET Gender = "F" WHERE Gender = "Female";
```
#### Confirm Renaming
<img width="123" height="103" alt="image" src="https://github.com/user-attachments/assets/ba69f54a-4295-4b89-8a40-47829e8ccf69" />

### Admission Date

This dataset included inconsistent date formats mixed with text, making it difficult to analyze temporal trends. The Admission_Date column was cleaned and converted into a standardized YYY-MM-DD format then updated to a DATE type. This involved parsing ISO dates (YYYY-MM-DD) directly, converting textual formats (e.g., Wednesday, January 31, 2024) and translating Excel-style serial numbers (e.g., “45292”) into calendar dates by calculating their offset from January 1, 1900. Excel incorrectly includes 1900-02-29 (a non-existent leap day), so we subtract 2 days to align with real-world dates.

```
SELECT
  Admission_Date,
  CASE
    WHEN STR_TO_DATE(Admission_Date, '%Y-%m-%d') IS NOT NULL THEN STR_TO_DATE(Admission_Date, '%Y-%m-%d')
    WHEN STR_TO_DATE(Admission_Date, '%W, %M %e, %Y') IS NOT NULL THEN STR_TO_DATE(Admission_Date, '%W, %M %e, %Y')
    WHEN STR_TO_DATE(Admission_Date, '%W, %M %d, %Y') IS NOT NULL THEN STR_TO_DATE(Admission_Date, '%W, %M %d, %Y')
    WHEN Admission_Date REGEXP '^[0-9]+$' THEN DATE_ADD('1900-01-01', INTERVAL CAST(Admission_Date AS UNSIGNED) - 2 DAY)
    ELSE NULL
  END AS parsed_date
FROM healthcare;
```
<img width="321" height="442" alt="image" src="https://github.com/user-attachments/assets/67fa5421-ebac-4b03-9500-917a9b49c190" />

To standardize these for analysis, a new column Admission_Date_Cleaned was created and updated. The update used CAST to ensure all values were treated as strings before parsing, which prevented errors when encountering native DATE types.
```
ALTER TABLE healthcare
ADD COLUMN Admission_Date_Cleaned DATE;
```
```
UPDATE healthcare
SET admission_date_cleaned = CASE
  WHEN Admission_Date REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' THEN CAST(Admission_Date AS DATE)
  WHEN Admission_Date REGEXP '^[0-9]+$' THEN DATE_ADD('1900-01-01', INTERVAL CAST(Admission_Date AS UNSIGNED) - 2 DAY)
  WHEN STR_TO_DATE(CAST(Admission_Date AS CHAR), '%W, %M %e, %Y') IS NOT NULL THEN STR_TO_DATE(CAST(Admission_Date AS CHAR), '%W, %M %e, %Y')
  WHEN STR_TO_DATE(CAST(Admission_Date AS CHAR), '%W, %M %d, %Y') IS NOT NULL THEN STR_TO_DATE(CAST(Admission_Date AS CHAR), '%W, %M %d, %Y')
  ELSE NULL
END;
```
#### Confirm New Column
<img width="172" height="302" alt="image" src="https://github.com/user-attachments/assets/7789db29-51ae-4254-962b-a54490bc4d6d" />

### City
The City column consists of a mixture of "Albuquerque","ALBUQUERQUE", "Albuque", "Atlanta", "Atl", "Baltimore", and "Balti". The data was standardized to "Albuquerque", "Atlanta", and "Baltimore" for consistency. 

```
UPDATE healthcare
SET City = 'Albuquerque' WHERE  City = 'Albuque';
SET City = 'Atlanta' WHERE City = 'Atl';
SET City = 'Baltimore' WHERE City = 'Balti';
```
```
UPDATE healthcare
	SET City = 
    CONCAT(
		UPPER(SUBSTRING(city,1,1)),
        LOWER(SUBSTRING(city,2,LENGTH(city)))
        )
```

#### Confirm Renaming

<img width="117" height="100" alt="image" src="https://github.com/user-attachments/assets/b6b76aa3-f8e5-4009-8cd7-489f895c01a9" />

### Education
To ensure consistency and improve the quality of analysis, the Education column was cleaned by standardizing similar or entries into unified categories. "Bachelor" and "Bachelor's" were consolidated into a single "Bachelor" label, while "High School (GED)" was simplified to "High School". "Associate," "Master," and "PhD" were preserved without change and "Unknown" was retained as a valid category for missing or ambiguous data.

```
UPDATE healthcare
SET Education = CASE
    WHEN Education IN ('Bachelor', 'Bachelor\'s') THEN 'Bachelor'
    WHEN Education = 'Master\'s' THEN 'Master'
    WHEN Education = 'High School (GED)' THEN 'High School'
    WHEN Education = 'PhD' THEN 'PhD'
    WHEN Education = 'Associate' THEN 'Associate'
    WHEN Education = 'Unknown' THEN 'Unknown'
    ELSE Education
END;
```
#### Confirm Renaming
<img width="97" height="162" alt="image" src="https://github.com/user-attachments/assets/95e3c358-869f-4c10-9b5e-68f9705e97f0" />

### Employment Status

There are multiple overlaping values in the Employment Status column. To improve consistency, the fields have been standardized into broader categories. This includes grouping the like-terms Employed, Employed (Part-time), Employed (Contract), Employed (Gig Work), and Gig Worker under the unified label Employed. Similarly, Self-employed and Freelance are grouped as Self-employed, while Self-employed (Business Closed) is reclassified as Unemployed. Student, Student (Part-time), Student (Full-time), and Student (Internship) are grouped under Student. Furthermore, Retired and Retired (Early) are consolidated under a single category: Retired.

```
UPDATE healthcare
  SET Employment_Status = CASE
    WHEN Employment_Status IN ('Employed', 'Employed (Gig Work)', 'Employed (Part-time)', 'Employed (Contract)', 'Gig Worker') THEN 'Employed'
    WHEN Employment_Status IN ('Self-employed', 'Freelance') THEN 'Self-employed'
    WHEN Employment_Status = 'Self-employed (Business Closed)' THEN 'Unemployed'
    WHEN Employment_Status = 'Unemployed' THEN 'Unemployed'
    WHEN Employment_Status IN ('Retired', 'Retired (Early)') THEN 'Retired'
    WHEN Employment_Status IN ('Student', 'Student (Part-time)', 'Student (Full-time)', 'Student (Internship)') THEN 'Student'
    END;
```
#### Confirm Grouping

<img width="145" height="141" alt="image" src="https://github.com/user-attachments/assets/db81cdfe-ef77-4f20-9e16-0763de62bb53" />


### Salary

The Salary column was cleaned and standardized to replace inconsistant formats. This involved removing currency symbols like $, stripping out parentheses from entries such as ($50,975), and ignoring any trailing descriptors like (Hourly), (Pension), or (Unstable). There was one value relabeled from 'missing' to 'unknown'. To support meaningful financial analysis, a new column Salary_Int was created to store cleaned salary values as integers.

#### Before Cleaning
<img width="208" height="367" alt="image" src="https://github.com/user-attachments/assets/bc167cf7-c7ea-42cb-a32e-59a170aecb84" />

```
UPDATE healthcare
SET Salary = COALESCE(REGEXP_SUBSTR(salary, '[0-9]{1,3}(,[0-9]{3})*'), 'Unknown');
```
#### After Cleaning
<img width="222" height="367" alt="image" src="https://github.com/user-attachments/assets/da1962ef-b119-41fc-80d2-eb64aeb21798" />

```
ALTER TABLE healthcare
ADD COLUMN Salary_Int INT;

UPDATE healthcare
SET Salary_Int = CASE
  WHEN Salary REGEXP '^[0-9]{1,3}(,[0-9]{3})*$' THEN REPLACE(Salary, ',', '')
  WHEN Salary = 'Unknown' THEN NULL
  ELSE NULL
END;
```
#### New Column
<img width="86" height="167" alt="image" src="https://github.com/user-attachments/assets/5977381d-5487-41cc-a7a2-87097b901098" />

### Credit Score
The Credit Score column was cleaned by identifying and standardizing non-numeric or inconsistent entries such as "n/a", "none", and "380 (typo)". These values were replaced with a uniform label "Unknown" to eliminate ambiguity.

```
UPDATE healthcare
SET Credit_Score = 'Unknown'
WHERE Credit_Score IN ('n/a','none')
OR Credit_Score LIKE '%(typo)%';
```

#### After Renaming
<img width="106" height="285" alt="image" src="https://github.com/user-attachments/assets/617b45d7-9860-4718-b13d-028d4cfeaf5d" />

To enable numeric analysis without losing "Unknown" entries, a new column Credit_Score_Int was added. Valid numbers were cast as integers, while non-numeric values remained untouched in the original column. This preserved data integrity and allowed accurate calculations.

```
ALTER TABLE healthcare
ADD COLUMN Credit_Score_INT INT;

UPDATE healthcare 
SET Credit_Score_INT = CASE
WHEN Credit_Score REGEXP '^[0-9]+$' THEN CAST(Credit_Score AS UNSIGNED)
  ELSE NULL
END;
```
#### New Column
<img width="130" height="348" alt="image" src="https://github.com/user-attachments/assets/47190f8c-bfc2-4709-be4d-a3271f49fea7" />


## Conclusion

This project successfully transformed a messy, inconsistent healthcare dataset into a clean, structured format ready for analysis and visualization. Through meticulous data cleaning in MySQL, critical issuses were addressed, suched as:

- Column Renaming: Improved query compatibility by replacing spaces with underscores.
- Duplicate Removal: Eliminated redundant records and standardized inconsistent labels.
- Missing Data Handling: Identified and replaced blank entries with uniform placeholders like "Unknown".
- Format Standardization: Unified gender, city names, employment statuses, salary formats, and credit score entries.
- Date Normalization: Converted varied date formats—including text and Excel serials—into a consistent YYYY-MM-DD format for reliable time-based analysis.

These transformations laid the groundwork for insightful visualizations in Power BI, enabling exploration of key questions around patient demographics, health outcomes, and financial indicators. By combining robust SQL-based data wrangling with dynamic dashboarding, the project demonstrates how healthcare organizations can unlock hidden insights and drive smarter decision-making from chaotic data.

# Executive Summary: Healthcare Insights Dashboard (2019–2024)
This dashboard provides a multi-dimensional view of healthcare trends across three U.S. cities: Atlanta, Albuquerque, and Baltimore, spanning the years 2019 to 2024. It integrates socioeconomic and health-related metrics to support data-driven decision-making in healthcare policy and planning.

## Key Highlights
- Average Salary: The reported average salary is $44K, offering context for economic conditions that may influence healthcare access and outcomes.
- Average Credit Score: A relatively healthy average score of 681.33 suggests moderate financial stability among the population sampled.
  
- Hospital Admissions by City:
  - Atlanta leads with 35% of admissions (101.1% relative index).
  - Baltimore and Albuquerque follow closely with 33% and 32%, respectively.
 
- Health Condition by Age Group:
	- Younger age groups (0–25, 26–35) show higher counts in “Excellent” and “Good” health.
	- Older groups (56–65, 65+) show increased prevalence of “Average” and “Poor” health conditions.

- Health Condition by City:
  	- All three cities show a mix of health conditions, with Atlanta slightly outperforming in “Excellent” health metrics.
  	  
- Filters Available:
  	- Users can refine insights by Year (2019 - 2024), Health Condition (Average, Excellent, Good, Poor) and Education Level, allowing for targeted analysis.

	  
## Implications
- Age-Specific Interventions: Tailored programs for older populations could mitigate the rise in poor health conditions.
- Socioeconomic Correlation: The interplay between salary, credit score, and health outcomes suggests a need for integrated health and financial wellness strategies.
- Resource Allocation: Cities with higher hospital admission rates and poorer health outcomes may benefit from increased healthcare funding and preventive care initiatives.

