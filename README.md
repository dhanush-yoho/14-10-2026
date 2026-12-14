# Task 1: Charts with Matplotlib

This exercise uses employee data to create four charts with Matplotlib.

## Files

- `task_1.py` — reads `employees.csv` and creates the charts.
- `employees.csv` — employee records used by the script.
- `requirements.txt` — Python packages needed to run the script.
- `average_salary_by_department.png` — bar chart of average salary by department, with values on the bars.
- `salary_histogram.png` — histogram of salaries using five bins.
- `employee_id_vs_salary.png` — scatter plot of employee ID versus salary, coloured by department with a legend.
- `monthly_sales.png` — line chart of monthly sales from January to June, with markers.

## Run on Windows

Open PowerShell in this folder and install the packages:

```powershell
py -m pip install -r requirements.txt
```

Run the script:

```powershell
py task_1.py
```

The script saves all four PNG files in the same folder as `task_1.py`.

## Data

The CSV should contain these columns: `id`, `name`, `department`, `salary`, and `city`. Keep `employees.csv` in this folder so the script can find it if the original Day 3 data file is unavailable.
