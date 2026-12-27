<img src=".github/cover.svg" alt="HR attrition in Power BI: share of employees who left, by years at the company" width="100%">

# HR analytics for Atlas Labs

A four-page Power BI report on headcount, pay, performance reviews and attrition for a fictional company of 1,470 employees.

## What the data shows

| Question | Answer |
| --- | --- |
| How many people left? | 237 of 1,470, a 16.1% attrition rate |
| Does overtime matter? | 30.5% of people working overtime left, against 10.4% of those who did not |
| Does travel matter? | 24.9% of frequent travellers left, against 8.0% of those who never travel |
| When do people leave? | Mostly in their first two years, when about one in three goes |

These are associations in the dataset. They do not show what caused people to leave.

## The report

| Overview | Demographics |
| --- | --- |
| ![Overview page with headcount cards and hiring trends](SS/1.jpg) | ![Demographics page](SS/2.jpg) |
| **Performance tracker** | **Attrition** |
| ![Performance tracker page](SS/3.jpg) | ![Attrition page with rates by tenure, overtime and travel](SS/4.jpg) |

## How it is built

- **Model.** Employee and date dimensions around a table of 6,709 performance reviews, with lookup tables for rating, satisfaction and education levels.
- **Date table.** Written in DAX, with calendar and fiscal periods. See [`DimDate.txt`](Datasets/DimDate.txt).
- **Measures.** Inactive relationships are switched on inside a measure with `USERELATIONSHIP()`, so one date table serves both hire dates and review dates.

```dax
TotalEmployeesDate =
CALCULATE(
    [TotalEmployees],
    USERELATIONSHIP( DimDate[Date], DimEmployee[HireDate] )
)
```

## Open it

1. Download [`My Work.pbix`](My%20Work.pbix).
2. Open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).

The source tables are in [`Datasets`](Datasets).

## Credits

The dataset and brief come from DataCamp's HR Analytics in Power BI case study.
