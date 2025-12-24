# 📊 Data Cleaning & Preparation – Marketing Campaign Dataset (Summary)

* This notebook focuses on end-to-end data cleaning and validation of a messy marketing campaign dataset to make it analysis-ready and business-reliable. The raw data contained inconsistent headers, incorrect data types, categorical typos, logical errors, and extreme outliers, all of which were systematically addressed using Python.

* The cleaning process began with standardizing column names by removing extra spaces, converting them to lowercase, and applying consistent snake_case formatting. Currency symbols and non-numeric characters were removed from the spend column, ensuring proper numeric conversion for financial analysis.

* Next, categorical inconsistencies were resolved using mapping logic (e.g., fixing misspelled channel names like Facebok and Insta_gram), and ghost values such as "N/A" were handled appropriately. Mixed boolean values (Yes/No, Y/N, 1/0) were normalized into a clean boolean format.

* The notebook also enforced logical data integrity checks, identifying impossible scenarios such as clicks exceeding impressions and campaign end dates occurring before start dates. These anomalies were corrected using rule-based fixes aligned with real-world business logic.

* Outliers in campaign spend were treated using winsorization to cap extreme values without deleting records, preserving dataset size while improving statistical stability. Additionally, feature engineering was performed by extracting seasonal information from campaign names, adding analytical depth to the dataset.

* Overall, this notebook demonstrates strong skills in data wrangling, validation, business-logic enforcement, and feature extraction, producing a clean, consistent, and analysis-ready dataset suitable for downstream EDA, reporting, or modeling.
