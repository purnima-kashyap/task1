# task1
task1
# Netflix Dataset – Data Cleaning Task (Google Sheets)

## 📌 Objective
The goal of this task was to clean and standardize a real-world dataset using Google Sheets, following professional data-cleaning practices. The final output is a clean, structured dataset ready for analysis.

---

## 📂 Dataset Used
**Netflix Movies and TV Shows Dataset**  
Source: Kaggle  
Files used:
- titles.csv (main dataset)
- credits.csv (not used for cleaning in this task)

---

## 🛠 Tools Used
- Google Sheets
- Microsoft Excel (for export)
- GitHub (for submission)

---

## 🔍 Data Cleaning Steps Performed

### 1. Data Import
- Downloaded dataset from Kaggle in CSV format
- Imported into Google Sheets
- Ensured headers and delimiters were correctly recognized

### 2. Data Exploration
- Froze header row
- Applied filters to all columns for efficient exploration

### 3. Missing Values Handling
- Identified missing values using filters
- Highlighted blank cells
- Missing values were retained where removal could cause data loss

### 4. Duplicate Removal
- Checked duplicates using `id` and `title`
- No duplicate rows were found
- Dataset contained 5,849 unique records

### 5. Text Standardization
- Cleaned text fields using:
  - TRIM
  - PROPER / UPPER (where required)
- Removed extra spaces and inconsistent formatting

### 6. Data Type Validation
- Validated numeric columns (runtime, IMDb scores, votes)
- Checked categorical columns (type, age certification)
- Verified release_year format

### 7. Cleaned Data Separation
- Created a new sheet named `Cleaned_Data`
- Copied only cleaned values (Paste Values Only)

### 8. Data Quality Notes
- Added a new column `Data_Quality_Notes`
- Documented observations such as missing IMDb data

### 9. Export
- Exported cleaned dataset as:
  - `Cleaned_dataset.xlsx`
  - `cleaned_dataset.csv`
