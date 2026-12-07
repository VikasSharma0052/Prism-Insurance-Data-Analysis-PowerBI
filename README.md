# Prism Insurance Pvt. Ltd. Data Analysis – MS SQL Server & Power BI

## Project Overview

This project focuses on analyzing insurance policy and claims data for Prism Insurance Pvt. Ltd. using Power BI. The raw dataset was first loaded into MS SQL Server for storage and structured handling, and then connected to Power BI to build an interactive dark-themed dashboard.

The main purpose of this project was to track total premiums, claims, and coverage amounts, understand claim statuses across different policy types, and analyze customer demographics such as gender and age group.

## Dataset Information

* Dataset: Prism Insurance Dataset

* Total Records: 10,004 (5,003 Male and 5,001 Female)

* Policy Types: Travel, Health, Auto, Life, and Home

The dataset includes details such as Policy Number, Claim Number, Customer ID, Gender, Age Group, Policy Type, Policy Status (Active/Inactive), Claim Status (Rejected, Settled, Pending), Premium Amount, Claim Amount, and Coverage Amount.

## Tools & Technologies

* Microsoft SQL Server – Data storage and loading

* Microsoft Power BI – Data modeling and dashboard creation

* Power BI Visuals – KPI Cards, Horizontal Bar Chart, Donut Chart, Area Chart, Ribbon Chart, Matrix Table, and Slicers

## Data Preparation & Dashboard Design

I started by importing the raw insurance data into MS SQL Server before connecting the database directly to Power BI.

The following steps were performed:

* Loaded the dataset into MS SQL Server and connected it to Power BI.

* Verified data types for financial fields, IDs, and categorical columns.

* Added top-level KPI cards to display total Premium Amount, Claim Amount, and Coverage Amount, along with a gender breakdown on the left panel.

* Built interactive slicers for Policy Number, Claim Number, and Customer ID so individual records can be filtered and inspected directly on the dashboard.

* Created charts to break down claim statuses, premium amounts by policy type, active vs. inactive policies, and claim amounts by age group.

* Added a matrix table to compare Pending, Rejected, and Settled claim amounts across each policy type, along with a detailed tabular view on a separate page.

## Business Questions Answered

Based on the visuals in the dashboard, this analysis answers the following questions:

1. What are the overall Premium Amount, Claim Amount, and Coverage Amount for the company?

2. How is the customer base distributed by gender?

3. What is the breakdown of claims by status (Rejected, Settled, and Pending)?

4. Which policy types generate the highest and lowest premium amounts?

5. What percentage of policies are currently active compared to inactive?

6. Which age groups account for the highest and lowest claim amounts?

7. How do Pending, Rejected, and Settled claim amounts vary across different policy types?

## Key Observations

* Total coverage stands at 600.55M, with total premiums collected at 5.98M and total claims reaching 16.91M.

* The customer base is almost evenly split by gender, with 5,003 Male and 5,001 Female policyholders.

* Out of all claims, 4.4K were Rejected, 3.4K were Settled, and 2.3K are still Pending.

* Travel insurance leads in premium generation at 2.48M, followed by Health (1.20M), Auto (0.96M), Life (0.73M), and Home (0.60M).

* A large portion of the policies are Inactive at 83.6% (8.36K), while only 16.4% (1.64K) remain Active.

* Adults account for the highest claim amount at 8.8M, followed by Elders at 6.4M, while Young Adults account for the lowest at 1.7M.

* In the claims breakdown by policy type, Travel recorded the highest total claim amount at 7,096,869.34 (4,282,858.09 Settled and 2,814,011.25 Pending), followed by Health at 3,432,319.02. Rejected claims show a 0.00 payout amount across all categories.

## Conclusion

Through this project, I practiced an end-to-end workflow by loading insurance data into MS SQL Server and connecting it to Power BI for reporting. I worked on building an interactive dark-themed dashboard with record-level slicers, KPI cards, and clear breakdowns of claims and policy performance.

This project helped me strengthen my skills in connecting SQL databases to Power BI and presenting complex insurance data in an easy-to-read format.
