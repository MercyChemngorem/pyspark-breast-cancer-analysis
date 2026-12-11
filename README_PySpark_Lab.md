# PySpark with NumPy and Pandas

This notebook analyzes the course dataset `breast_cancer.csv` using PySpark, NumPy, Pandas, and Matplotlib.

## Run the notebook

1. Download `CGLabC4M3_Final_Submission.ipynb` and the course copy of `breast_cancer.csv`.
2. Place both files in the same folder. Open the notebook in a Python environment with Java, PySpark, NumPy, Pandas, and Matplotlib available.
3. Restart the kernel and run all cells. Confirm the cells finish successfully and save the notebook with its outputs.

## Expected results

| Check | Expected result |
| --- | --- |
| Dataset shape | 569 rows and 33 columns |
| Diagnosis counts | 357 benign and 212 malignant |
| Malignant relative frequency | 37.26% |
| Sum of sample standard deviations across the 30 numeric measurement columns | 1,047.1416 |
| Spark session verification | `yes` at startup and after shutdown |

The standard deviation calculation excludes record IDs and the empty CSV column.

## Submit in Canvas

1. Open **Lab: PySpark with NumPy and Pandas** in Canvas and launch CodeGrade. Refresh the Canvas page if the CodeGrade session has expired.
2. Click **+ Create Submission** and upload `CGLabC4M3_Final_Submission.ipynb`.
3. Check the AutoTest results in CodeGrade and the score in the Canvas gradebook.

The assignment instructions ask for the notebook upload. Keep this README and the CSV for reference and local execution.
