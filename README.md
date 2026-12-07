# NHS Appointment Utilisation Analysis (January 2020 – June 2022)

**Tools:** Python, Jupyter Notebook, pandas  
**Context:** LSE Data Analytics Career Accelerator, 2026. Course 2 of 3 (Data Analytics using Python).

## The business question
The NHS faces a choice in responding to a growing population: should it expand capacity, or make better use of its existing resources? Missed appointments create significant costs and waste healthcare resources.

This analysis answered four questions:
1. What was the monthly capacity utilisation rate between January 2020 and June 2022?
2. What was the missed appointment rate by Integrated Care Board (ICB) region?
3. How did missed appointment rates change over this period?
4. Was there a relationship between booking lead time and missed appointments?

## The data
- NHS appointment data: `actual_duration.csv`, `appointments_regional.csv` and `national_categories.xlsx`
- ICB names and codes from the Office for National Statistics, used to match ICB codes to region names

## What I did
- Wrote a function to clean and validate each dataset: no missing values were found, and 21,604 duplicate rows were removed
- Merged the appointment data with ICB region names; two retired ICB codes (about 4.3% of rows) had no match and were excluded
- Calculated monthly capacity utilisation against the NHS maximum of 1.2 million appointments per day
- Calculated missed appointment rates by region, by month and by booking lead time
- Visualised the results with line and bar charts, using the colour-blind-friendly viridis palette

## Key findings
- **Capacity was not the main constraint:** utilisation fell below 45% in early 2020, then recovered to about 85% by 2022, never reaching full capacity
- **Missed appointments affected every region:** rates ranged from under 3% (Mid and South Essex) to nearly 6% (Black Country)
- **Missed appointments stayed high after COVID-19:** they fell below 3% in early 2020, peaked near 5% in late 2021, and were still about 4.5% by mid-2022
- **Longer lead times meant more no-shows:** missed appointments rose from under 2% for same-day bookings to over 8% for bookings made more than 28 days ahead

## Key chart
![Missed appointments by booking lead time (%)](missed_appointments_pct_leadtime.pdf)

## Recommendations
- Optimise existing resources before expanding capacity
- Reduce long booking lead times and strengthen appointment reminders
- Investigate barriers to attendance using patient surveys, reminder-system data and regional demographic data
- Keep monitoring missed appointment trends

## Files
- `Geffen_Lisa_DA201_Assignment_Notebook.ipynb`: the full analysis in Python
- `Geffen_Lisa_DA201_Assignment_Report.pdf`: technical report
- `Geffen_Lisa_DA201_Assignment_Presentation.pdf`: stakeholder presentation
- `actual_duration.csv`: NHS appointment duration data
- `ICB_APR_2026_EN_NC.csv`: ICB names and codes (Office for National Statistics)
- `missed_appointments_pct_leadtime.png`: missed appointment rate by booking lead time

*Note: `appointments_regional.csv` and `national_categories.xlsx` are not included because they exceed GitHub's 25 MB limit. They are publicly available from NHS England.*


