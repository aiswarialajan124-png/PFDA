# PFDA 
This repository is for Programming for Data Analytics.It contains weekly assignment and project notebook called wind_analysis.ipynb

## Repository structure
```
.
├── assignments/        
│   ├── assignment_6_Weather.ipynb
│   ├── assignment02-bankholidays.py
|   ├── assignment03-pie.ipynb
│   └── assignment04-population.ipynb
├── project/        
    ├── wind_analysis.ipynb
│   └── README.md
└── README.md   
```

## Assignments

| # | File | What it does |
|---|------|--------------|
| 2 | `assignment02-bankholdiays.py` | Prints the bank holidays in Northern Ireland, then only those unique to Northern Ireland (not shared with the rest of the UK). |
| 3 | `assignment03-pie.ipynb` | Pie chart of email domains for 1,000 people from a CSV file. |
| 4 | `assignment04-population.ipynb` | Analyses differences between the sexes by age in Ireland (weighted mean age, population differences, an age-group comparison around a chosen age, and the region with the biggest difference). |
| 6 | `assignment_6_Weather.ipynb` | Knock Airport weather data from Met Éireann: temperature (raw, daily mean, monthly mean) and wind speed (raw, 24-hour rolling, daily max, monthly mean of daily max). |

## Big Project: Wind Analysis

A notebook (`wind analysis.ipynb`) that demonstrates data analysis on historic
weather data, focused on wind speeds around Ireland with windfarms in mind.
It uses Met Éireann historical data and look at questions such as how much
wind power is available at a location, how it varies by time of day and year,
and whether wind speeds show a long-term trend.

Full details will be in the project's own README: [`project/README.md`](project/README.md).

## Requirements

- Python 3.x
- Jupyter Notebook or JupyterLab
- Libraries: `pandas`, `matplotlib` (add others as needed, e.g. `numpy`)

## Getting Started

```bash
git clone [repository URL]
cd [repository name]
jupyter notebook
```

Run the `.py` file with:

```bash
python assignments/assignment02-bankholdiays.py
```

## Author
Aiswaria Lajan