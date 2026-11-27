# Healthcare-Data-Cleaning-Excel
Cleaned a messy clinic dataset using Excel, standardizing dates and currencies, and built a Pivot Table to analyze revenue.

Project Overview
I took a raw, messy dataset of 1,000 clinic appointments and transformed it into a clean, actionable dashboard to analyze revenue by department.

Tools Used
Microsoft Excel

Data Cleaning (Find & Replace, Text to Columns)

Pivot Tables & Bar Charts

The Data Cleaning Process
The raw data had several real-world formatting issues that needed fixing before analysis:

Date Standardization: The appointment dates were in five different formats (e.g., 2026/02/26, 12-Jun-2024, August 05, 24). I used the "Text to Columns" feature to standardize all dates to a single format (DD-MMM-YYYY).

Categorical Cleaning: The "Gender" column contained inconsistent entries (F, female, M, male, 1, 0). I standardized them to "Male" and "Female". The "Follow-up" column was similarly cleaned to "Yes" and "No".

Currency Formatting: The "Billing Amount" column contained mixed currency symbols (£, €, $, Rs). I stripped the symbols to allow Excel to recognize the values as numerical data.

The Analysis
After cleaning the data, I created a Pivot Table to calculate the Sum of Billing Amount per Department.

Key Insight:

Neurology generated the highest total billing revenue (71,267).

Cardiology generated the lowest (58,035).
<img width="1600" height="900" alt="WhatsApp Image 2026-10-30 at 7 52 43 PM" src="https://github.com/user-attachments/assets/0bd54efd-ee3f-43a7-bb4d-d7f5ab63e216" />

<img width="1570" height="823" alt="Portfolio2" src="https://github.com/user-attachments/assets/01bead57-952f-4faf-b818-59f2906947e8" />

<img width="1062" height="798" alt="Potfolio3" src="https://github.com/user-attachments/assets/e4d02af8-8149-4008-8fb2-4a34c7f9cce8" />


<img width="1083" height="739" alt="Portfolio1" src="https://github.com/user-attachments/assets/984291e2-6ea1-457e-bbc0-5a53a8039d0f" />
