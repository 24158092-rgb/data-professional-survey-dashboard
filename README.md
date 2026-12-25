# Data Professional Survey Dashboard

An interactive Power BI dashboard of a 2022 survey of 630 people working in, or trying to enter, data roles. It covers salary, job satisfaction, favourite programming languages and how hard it was to break into data.

![Dashboard](dashboard.png)

## What the survey shows

- **Pay:** data scientists had the highest average salary, about $94k, against about $55k for data analysts. Only 25 data scientists answered, compared with 381 analysts.
- **Satisfaction:** people rated their salary 4.27 out of 10 on average, and their work/life balance 5.74.
- **Languages:** Python was the favourite of 420 of the 630 respondents (67%), followed by R with 101.
- **Breaking into data:** 32% found it difficult or very difficult, 26% found it easy or very easy, and 43% said neither.
- **Location:** 261 respondents (41%) live in the United States and 73 (12%) in India.

## How it was built

1. Cleaned the survey in Power Query, including grouping the free-text "Other" answers.
2. Estimated an average salary from each salary range by taking its midpoint.
3. Built the report with cards, gauges, a bar chart, a treemap, a donut chart and a stacked column chart.

## Limits of the data

- Salaries were collected as ranges, so the averages are estimates. The top range, "225k+", is counted as 225k.
- Some groups are very small, such as 3 data architects and 5 database developers.
- The survey was voluntary, so it may not represent all data professionals.

## Files

- `data-professional-survey.pbix`: the Power BI report. Open it with the free Power BI Desktop.
- `dashboard.png`: a picture of the dashboard.

## Credits

The survey data and project idea come from [Alex The Analyst's Power BI series](https://github.com/AlexTheAnalyst/Power-BI). I built this dashboard as a guided project to practise Power Query and report design.
