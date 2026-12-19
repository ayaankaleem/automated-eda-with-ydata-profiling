# Automated EDA with ydata-profiling

Exploratory Data Analysis on a student dataset using Python and ydata-profiling. The full report was generated in about 4.5 seconds.

## Dataset
- 503 rows and 12 columns
- Columns: Student_ID, Name, Gender, Age, Department, City, Study_Hours, Sleep_Hours, Attendance, Marks, Internet_Access, Placement_Status

## Key Findings
- Study_Hours and Marks are strongly correlated (0.73)
- About 2.4-2.6% missing values in City, Sleep_Hours, Attendance and Internet_Access
- 3 duplicate rows found
- Study_Hours has a possible outlier (max 15 hours, average about 4.5 hours)
- 60.8% of students are placed

## Tools Used
- Python
- Pandas
- ydata-profiling

## How to Run
pip install ydata-profiling pandas
python eda.py

## Report
Open report.html in your browser to see the full profiling report.
