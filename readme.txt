📁 Folder Structure and Description
1. Architecture Explaination.pdf
Contains the detailed explanation of the Data Warehouse architecture — describing how data flows from ingestion to reporting.

2. Data/
Includes the data files at different stages of processing:
Bronze: Raw data ingested from source (sales.csv)
Silver: Cleaned and transformed data
Gold: Final dimensional and fact tables used for reporting
Also contains the assumptions made about the dataset.

3. Automation/
Contains automation setup details:
Trigger_Configuration.png – shows the ADF trigger setup
Pipeline_Diagrams.png / JSON files – Azure Data Factory pipeline definitions for ingestion and transformation

4. Scripts/
Includes transformation and analysis notebooks:
Bronze_to_Silver.ipynb – data cleaning and standardization
Silver_to_Gold.ipynb – building fact and dimension tables
Gold_SQL_Query.ipynb – SQL queries for data analysis and verification

5. Power Bi Dashboard/
Contains:
Sales_Dashboard.pbix – Power BI dashboard file
Dashboard_Screenshot.png – snapshot of the final dashboard view

6. Warehouse Architecture/
Includes visual representations of:
Data Model Diagram
Warehouse Design Overview