# Customer Call List — Data Cleaning Project (Python)

A data cleaning project using **Python (pandas)** to clean and prepare a raw customer call list dataset for analysis. The script handles duplicates, inconsistent formatting, missing values, and unnecessary columns — producing a clean, ready-to-use dataset.

---

## Files

| File | Description |
|------|-------------|
| `_63_Data_Cleaning.ipynb` | Jupyter Notebook with full cleaning script |
| `Customer Call List.xlsx` | Raw input dataset |

---

## Cleaning Steps Applied

### 1. Remove Duplicates
```python
dfe = dfe.drop_duplicates()
```

### 2. Drop Unwanted Columns
```python
dfe = dfe.drop(columns="Not_Useful_Column")
```

### 3. Clean Last Name Column
Stripped special characters (`123 . / _`) from the `Last_Name` field:
```python
dfe["Last_Name"] = dfe["Last_Name"].str.strip("123./_")
```

### 4. Standardize Phone Numbers
Removed all non-alphanumeric characters using regex, then reformatted to `XXX-XXX-XXXX`:
```python
dfe['Phone_Number'] = dfe['Phone_Number'].str.replace('[^a-zA-Z0-9]', '', regex=True)
dfe['Phone_Number'] = dfe['Phone_Number'].apply(lambda x: x[0:3] + '-' + x[3:6] + '-' + x[6:10])
```
Cleaned up null artifacts (`nan--`, `Na--`) produced during formatting.

### 5. Split Address Column
Split the combined `Address` field into three separate columns:
```python
dfe[["Street_address", "State", "Zip Code"]] = dfe["Address"].str.split(',', n=2, expand=True)
dfe = dfe.drop(columns="Address")
```

### 6. Standardize Categorical Values
Replaced `Yes/No` with `Y/N` for consistency:
```python
dfe["Paying Customer"] = dfe["Paying Customer"].str.replace('Yes', 'Y')
dfe["Do_Not_Contact"] = dfe["Do_Not_Contact"].str.replace('Yes', 'Y')
```

### 7. Handle Missing Values
```python
dfe = dfe.fillna("")
dfe = dfe.replace("N/a", "")
```

### 8. Filter Out Unwanted Rows
Removed customers who requested no contact and those with no phone number:
```python
dfe = dfe[dfe['Do_Not_Contact'] != 'Y']
dfe = dfe[dfe["Phone_Number"] != '']
```

### 9. Reset Index
```python
dfe = dfe.reset_index(drop=True)
```

---

## Tools & Libraries

| Tool | Purpose |
|------|---------|
| Python | Core language |
| pandas | Data manipulation and cleaning |
| Jupyter Notebook | Development environment |

---

## Requirements

```bash
pip install pandas openpyxl
```

---

## Key Concepts Used

- `drop_duplicates()` — remove repeated rows
- `str.strip()` / `str.replace()` — string cleaning
- `lambda` functions — custom transformations
- `regex` — pattern-based text cleaning
- `str.split(expand=True)` — splitting columns
- `fillna()` / `replace()` — handling nulls
- Boolean filtering — row-level filtering
- `reset_index()` — reindexing after filtering

## Author: Mohamed Salah
This project is part of my portfolio, showcasing the Python & Pandas skills essential for data analyst roles. If you have any questions, feedback, or would like to collaborate, feel free to get in touch!
