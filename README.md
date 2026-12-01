Smoking & Health Analysis Dashboard

Tool: Microsoft Power BI | Project: Data Analysis & Visualization

1. Project Overview

An interactive dashboard designed to explore smoking patterns and their relationship with health indicators, including blood pressure, cholesterol levels, age groups and diagnosed health conditions.

2. Key Performance Indicators

- Total Patients
- Total Current Smokers
- Patients with Organ Records
- Patients with Health Condition Records

3. Data Analysis

The dashboard explores:

- Average Cigarettes Consumed Per Day
- Smoking Status Distribution
- Organ-wise Health Condition Distribution
- Systolic and Diastolic Blood Pressure by Age Group
- Patient Distribution by Age Group
- Smoking Exposure and Health Conditions

4. DAX Measures & Calculations

Measure| Calculation
Total Patients| DISTINCTCOUNT(Patient_ID)
Current Smokers| DISTINCTCOUNT with Current Smoker filter
Patients with Organ| DISTINCTCOUNT with non-blank organ filter
Patients with Condition| DISTINCTCOUNT with non-blank condition filter
Average Cigarettes| AVERAGE(Cigarettes_Per_Day)
Average Cholesterol| AVERAGE(Total_Cholesterol_mg_dL)
Average Systolic BP| AVERAGE(Systolic_BP_mmHg)
Average Diastolic BP| AVERAGE(Diastolic_BP_mmHg)

Calculated Categories:

- Age Groups: 18–29, 30–44, 45–59 and 60+.
- BP Risk Categories: High, Elevated and Lower Range, based on systolic and diastolic blood pressure readings.

5. Dashboard Preview
"Smoking & Health Analysis"
<img width="1182" height="780" alt="Smoking And Health pic" src="https://github.com/user-attachments/assets/a772aa34-0c97-49fb-bdc0-3987a841f285" />


7. Key Insights

The dashboard highlights differences in smoking status, cigarette consumption, blood pressure and health-condition distribution across patient groups.

7. Recommendations

- Promote awareness of smoking-related health risks.
- Explore blood pressure patterns across age groups.
- Use health indicators to identify areas for further investigation.

8. Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Visualization


This project demonstrates how data analysis and interactive visualization can help explore relationships between smoking habits and health indicators.

Note: The dashboard identifies patterns and associations; it does not establish medical causation.
