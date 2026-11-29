# HR Analytics Dashboard | Power BI

A college team project: an interactive Power BI dashboard that turns raw monthly attendance sheets into clear KPIs for presence, work from home (WFH) and sick leave.

![HR Analytics dashboard](images/dashboard.png)

## Project Overview

Final-year college mini project, built by a team of four (me and three classmates).

**My role: team lead, analyst and dashboard developer.**

- Led the team and coordinated with our faculty
- Developed the Power BI dashboard
- Carried out the analysis
- Oversaw the project documentation

The attendance data came as separate monthly Excel sheets, with one row per employee and one column per day, filled with status codes (P, WFH, SL, PL, WO and so on). We cleaned and combined the sheets into one table and built a dashboard HR could use to track attendance without opening the spreadsheets.

**Short version:** Employees were present on 81% of working days, worked from home on 10%, and took sick leave on under 1%. Thursdays and Fridays have the lowest office presence.

## Key Findings

*Based on 99 employees from April to June 2022. Working days exclude weekly offs and holidays, and Presence % counts days marked Present (WFH is counted separately).*

- **Presence 81.3%, WFH 10.1%, sick leave 0.9%** of working days.
- **Thursday and Friday are the weakest days.** Presence is 78.9% and 77.6%, against 83 to 84% from Monday to Wednesday. WFH is highest on Friday (12.4%).
- **WFH grows each month:** 8.5% in April, 10.0% in May and 12.7% in June. June has more missing entries, so treat that figure as indicative.
- **WFH is concentrated.** 61 of 99 employees worked from home at least once, and the top 10 account for 55% of all WFH days.
- **Sick leave is rare.** 26 of 99 employees took any, with a maximum of 4 days each.

## Dashboard Features

- KPI cards for Presence %, WFH % and Sick Leave %
- Month slicer
- Employee-level table with all three percentages
- Daily attendance grid by employee
- Presence donut chart, plus area charts for WFH % and sick leave % over time
- Day-of-week breakdown of presence, WFH and sick leave

## KPIs Created

Total Working Days · Present Days · Presence % · WFH Count · WFH % · Sick Leave Count · Sick Leave %

## Data Preparation

Done in Power Query:

- Removed unnecessary rows and columns, promoted headers and set data types
- Unpivoted each monthly sheet from one column per day into one row per employee per day
- Combined the monthly sheets with a parameter and a custom function

Data issues in the raw file:

- About 15% of cells are blank (1,165 of 7,657 employee-days), mostly in the June sheet
- 24 employee codes are shared by more than one name, so employees are identified by name

## Dataset

- Employee attendance workbook (sample data for a company called "AtliQ"), covering April to June 2022
- Despite the file name (`Attendance-Sheet-2022-2023.xlsx`), it contains only these three months
- 99 employees, with status codes such as P, WFH, SL, PL, WO and HO

## Limitations

- Only three months of data, so no seasonal patterns can be seen
- No department or role information, so department-level analysis isn't possible
- June has many missing entries

## Tools

Power BI · Power Query (M) · DAX · Microsoft Excel

## Ideas for Future Work

- Department-wise insights
- Power BI Service auto-refresh
- Absenteeism forecasting (needs more months of data)

## Project Files

- `HR Analytics.pbix`: the dashboard
- `Attendance-Sheet-2022-2023.xlsx`: the attendance data
- `Documentation.docx`: project documentation
- `images/`: dashboard screenshot
