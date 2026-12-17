# AEGIS-Cyber-Intelligence
An Excel-based cybersecurity analytics project exploring 2025 cyberattack trends, root causes, attack types, industry distribution and financial impact.

AEGIS Cyber Intelligence is an Excel-based cybersecurity analytics project that explores cyberattack incidents, identifies common attack patterns, examines their root causes, and evaluates their financial impact.
The project uses synthetic cybersecurity datasets to demonstrate how data cleaning, data modelling, and analysis can turn raw incident records into meaningful cybersecurity insights.

**Project Overview**

Cybersecurity incidents generate large amounts of data. Analysing this information can help organisations understand attack patterns, identify vulnerabilities, and make more informed security decisions.

This project analyses 500 synthetic cyberattack incidents recorded for 2025 and examines their distribution across different months, attack types, industries, root causes, and financial losses.

**Tools and Technologies**

Microsoft Excel 2021

Power Query – Data cleaning and transformation

Power Pivot – Data modelling and table relationships

PivotTables and PivotCharts – Data analysis and visualisation

Excel Slicers – Interactive dashboard filtering

Claude AI – Assistance with generating synthetic datasets

**Dataset Description**

The project uses four related datasets:

Company - Company information

Cyber_Attacks - Cyberattack incident records

Industry_Lookup - Industry classifications

Attack_Type_Lookup - Attack type classifications

__Data note_: All datasets are synthetic and were created for educational and portfolio purposes. They do not represent actual organisations or verified real-world cyber incidents._

**Data Modelling**

The four datasets were cleaned and organised into a relational data model using Power Pivot.

The model contains three relationships:

Industry_Lookup → Company

Company → Cyber_Attacks

Attack_Type_Lookup → Cyber_Attacks

This structure supports analysis across companies, industries, and attack categories.

**Key Analysis and Findings**

The project investigated seven areas:

1. Total cyberattack incidents: 500 incidents were recorded in the synthetic dataset.

2. Monthly attack trends: December recorded the highest number of incidents (65), followed by October (51) and February (49).

3. Root causes: Human Error/Social Engineering was the leading recorded root cause, accounting for 150 incidents (30%).

4. Attack types: Phishing was the most frequently recorded attack type, with 129 incidents (25.8%).

5. Industry distribution: Banking & Fintech recorded the highest number of incidents (86), followed by Retail & E-commerce (83) and Healthcare (78).

6. Financial impact: Total recorded financial loss across all 500 incident records was $51,624,000.

7. Attack attempts: The dataset recorded 112,190 attack attempts. Cryptojacking accounted for the highest number (43,183), despite representing only 26 incidents.

**Financial Loss Note**

The total financial loss of $51,624,000 includes all incident records. Of this amount, $48,507,640 was associated with records linked to named companies, while $3,116,360 was associated with records with blank or unmatched company information.

**Dashboard**

The interactive Excel dashboard presents the analysis through KPI cards, charts, and slicers.

It provides an overview of:

1. Total attack incidents

2. Total attack attempts

3. Financial losses

4. Monthly attack trends

5. Root causes

6. Attack types

7. Industry distribution

8. Company-level financial losses

**Project Structure**

The repository contains the Excel workbook, dashboard screenshot, project report, datasets, and Power Pivot relationship diagram.

**Project Objectives**

1. Demonstrate practical data cleaning and transformation.

2. Build a relational data model using Power Pivot.

3. Analyse cybersecurity incident patterns.

4. Identify prominent attack types and root causes.

5. Examine financial losses and attack attempts.

6. Communicate findings through an interactive dashboard.

**Conclusion**

AEGIS Cyber Intelligence demonstrates how data analytics can support cybersecurity monitoring and decision-making. By combining data preparation, relational modelling, analysis, and visualisation, the project transforms synthetic cybersecurity records into structured insights.

**Project focus**: Cybersecurity Analytics | Data Analysis | Excel | Data Modelling

Developed as a personal data analytics portfolio project.

## Project Files

Explore the resources developed for this project:

### Dashboard

- [Excel Analytics Workbook](Dashboard/AEGIS_Cyber_Intelligence.xlsx)
- [Dashboard Preview](Dashboard/Dashboard.png)

### Documentation

- [Detailed Project Report](Documentation/AEGIS_Cyber_Intelligence_Project_Report.docx)

### Datasets

- [Company Dataset](Data/Company.csv)
- [Cyber Attacks Dataset](Data/Cyber_Attacks.csv)
- [Industry Lookup Dataset](Data/Industry_Lookup.csv)
- [Attack Type Lookup Dataset](Data/Attack_Type_Lookup.csv)

### Data Model

- [Power Pivot Relationship Diagram](Images/Relationship Diagram.png)

