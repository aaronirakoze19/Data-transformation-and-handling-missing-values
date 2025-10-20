# Data-transformation-and-handling-missing-values
# Data Transformation & Cleaning — Handling Missing Values

 What this notebook covers
- Loading a raw dataset into a pandas DataFrame
- Inspecting data quality (shape, dtypes, missing value counts)
- Detecting missing values (`NaN`, empty strings, special placeholders)
- Common strategies for handling missing values:
  - **Drop** rows/columns with too many missing values
  - **Fill** with constants (e.g., 0, "Unknown") or summary stats (mean/median/mode)
  - **Forward/Backward fill** for time‑series
  - **Type‑safe conversions** (e.g., coercing to numeric dates)
- Basic transformations after cleaning (renaming columns, trimming strings, fixing cases)
- Saving the clean dataset

 Requirements
- Python 3.8+
- Recommended libraries:
  ```bash
  pip install pandas numpy matplotlib
  ``
  
## 🧪 Typical cleaning steps in the notebook
- **Preview & audit**
  ```python
  df.shape, df.dtypes, df.isna().sum().sort_values(ascending=False)
  ```
- **Drop heavy‑missing columns/rows**
  ```python
  df = df.dropna(axis=1, thresh=int(0.6*len(df)))  # keep cols with ≥60% non‑missing
  df = df.dropna(subset=["critical_column"])       # drop rows missing critical fields
  ```
- **Fill numeric & categorical**
  ```python
  df["age"] = df["age"].fillna(df["age"].median())
  df["city"] = df["city"].fillna("Unknown")
  ```
- **Time‑series forward/backward fill**
  ```python
  df = df.sort_values("date")
  df["stock"] = df["stock"].ffill().bfill()
  ```
- **Coerce/standardize**
  ```python
  df["amount"] = pd.to_numeric(df["amount"], errors="coerce")
  df["date"] = pd.to_datetime(df["date"], errors="coerce")
  df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
  ```

 Outputs
- Cleaned DataFrame (in‑memory)
- Optional: export to file
  ```python
  df.to_csv("clean_data.csv", index=False)
  ```



 File structure (suggested)
```
project/
├─ data/
│  ├─ raw.csv
│  └─ clean_data.csv
├─ notebooks/
│  └─ data transformation and cleaning handle missing values.ipynb
└─ README.md
