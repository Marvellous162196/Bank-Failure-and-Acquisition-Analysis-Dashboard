# Bank Failure and Acquisition Analysis Dashboard

## Project Overview

The Bank Failure and Acquisition Analysis Dashboard was developed to analyze historical trends in bank failures, acquisitions, and financial losses within the banking sector. Using interactive visualizations, the dashboard provides a comprehensive view of bank closure trends, funds allocated to failed institutions, geographical loss distribution, and the organizations responsible for acquiring distressed banks.

The project enables users to explore historical banking data through dynamic filters and uncover insights that support financial risk assessment, regulatory oversight, and strategic decision-making.

---

## Business Problem

Bank failures can have significant economic consequences, affecting financial stability, investor confidence, and regulatory policy. Understanding when failures occur, where they are concentrated, which institutions are most affected, and how acquisitions are handled is essential for regulators, financial analysts, and banking professionals.

This project was developed to analyze historical bank failure data in order to identify long-term trends, highlight the institutions that acquired failed banks, examine the geographical distribution of financial losses, and determine which banks experienced the largest losses. The dashboard also provides interactive filtering capabilities that allow users to explore the data by closing date, state, bank name, and acquiring institution.

---

## Dataset

The analysis was performed using historical bank failure records containing information on failed financial institutions, acquisition details, closing dates, locations, and associated financial losses.

Data preparation involved handling missing values, standardizing bank names and state abbreviations, converting financial values into numerical formats for analysis, validating date fields, removing duplicate records, and reviewing outliers to ensure accurate reporting and visualization.

---

## Methodology

The project combined data cleaning, aggregation, and interactive dashboard design to transform historical banking records into actionable insights.

Key performance indicators were created to summarize the total number of bank closures and total funds allocated. Time-series analysis was used to visualize closure trends across different years, while categorical analysis ranked acquiring institutions and banks according to acquisition activity and financial losses.

Geographical analysis was performed using treemaps and regional comparisons to identify states with the highest concentration of losses. Additional visualizations ranked cities and states based on financial impact, providing a more detailed understanding of regional banking distress. Interactive filters allow users to explore specific periods, institutions, locations, and acquisition events.

---

## Dashboard Features

The dashboard provides KPI cards displaying total bank closures and total funds allocated, alongside interactive charts that visualize closure trends over time, top acquiring institutions, total financial losses by bank, geographical fund distribution, and loss rankings by state and city.

Users can dynamically filter the dashboard by closing date, state, bank name, and acquiring institution to perform focused analysis and answer specific business questions.

---

## Key Findings

The analysis identified **551 recorded bank closures**, with approximately **$5.71 million** in funds allocated to manage failed institutions.

The time-series analysis revealed a significant increase in bank failures between **2008 and 2010**, reflecting the impact of the global financial crisis on the banking industry. This period experienced the highest concentration of bank closures within the dataset.

The dashboard also showed that acquisitions were concentrated among a relatively small number of financial institutions, indicating that only a few organizations played major roles in absorbing failed banks.

Geographical analysis highlighted **Georgia, Illinois, Florida, and California** as some of the states experiencing the highest levels of financial losses associated with bank failures. In addition, several institutions, including **The First State Bank** and **Premier Bank**, recorded some of the largest individual losses, emphasizing the uneven financial impact across failed banks.

---

## Business Recommendations

The findings demonstrate the importance of continuous monitoring of banking performance and financial health. Regulators can use similar dashboards to identify emerging patterns of financial distress before they escalate into widespread failures.

Financial institutions can leverage historical acquisition trends to improve merger and acquisition strategies, while investors and analysts can use geographical risk patterns to strengthen portfolio risk assessments. Integrating economic indicators such as unemployment rates, inflation, and GDP growth would further improve the analytical value of the dashboard and provide deeper insights into the factors influencing bank failures.

---

## Tools Used

* Microsoft Power BI
* Microsoft Excel
* Power Query
* DAX

---

## Conclusion

This project demonstrates how business intelligence tools can transform historical financial data into meaningful insights that support regulatory oversight, risk management, and strategic planning. Through interactive visualizations, users can identify historical banking trends, understand the regional distribution of financial losses, and evaluate the institutions involved in resolving bank failures.

Future enhancements could include integrating real-time banking data, incorporating macroeconomic indicators to strengthen trend analysis, developing predictive models to identify institutions at risk of failure, and automating data refresh processes to ensure the dashboard remains current and relevant.
