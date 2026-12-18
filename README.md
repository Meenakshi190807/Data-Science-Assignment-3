# Data-Science-Assignment-3
Skillnexis-Data Science-Assignment 3

1. Tasks Performed
1. Handle Missing Values: Filled missing Calories with the median and missing Date using the sequential date pattern.
2. Remove Duplicates: Removed duplicate records.
3. Filter Rows: Removed records where Duration was greater than 120 minutes.
4. Create New Columns:
   - Calories_per_Minute – Calories burned per minute.
   - Intensity – High, Moderate or Low based on Pulse.
2. Python Program
import pandas as pdimport numpy as np# Load datasetdf = pd.read_csv("data.csv")# Handle missing valuesdate_text = df["Date"].astype("string")date_text = date_text.str.replace("'", "", regex=False)date_text = date_text.str.strip()date_text = date_text.replace({"20201226": "2020/12/26"})df["Date"] = pd.to_datetime(    date_text, format="%Y/%m/%d", errors="coerce")df.loc[df["Date"].isna(), "Date"] = pd.Timestamp("2020-12-22")df["Calories"] = df["Calories"].fillna(    df["Calories"].median())# Remove duplicatesdf = df.drop_duplicates()# Filter rowsdf = df[df["Duration"] <= 120].copy()# Create new columnsdf["Calories_per_Minute"] = (    df["Calories"] / df["Duration"]).round(2)df["Intensity"] = np.where(    df["Pulse"] >= 120, "High",    np.where(df["Pulse"] >= 100, "Moderate", "Low")

3. Output
Cleaning Results:
Description	Result
Original rows	32
Duplicate rows removed	1
Invalid duration rows removed	1
Final rows	30
Missing values remaining	0
Sample Cleaned Dataset:
Duration	Pulse	Calories	Calories/Minute	Intensity
60	110	409.1	6.82	Moderate
60	117	479.0	7.98	Moderate
60	103	340.0	5.67	Moderate
45	109	282.4	6.28	Moderate
45	117	406.0	9.02	Moderate
