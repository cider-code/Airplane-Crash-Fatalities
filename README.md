# Airplane Crash Fatalities: Where, Who, and How Many

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-M-217346)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)

A Power BI dashboard that looks at decades of airplane crash records to see where the deadliest accidents happened, which operators and routes show up most, and how fatalities are spread around the world.

![Dashboard preview](https://github.com/cider-code/Airplane-Crash-Fatalities/blob/main/Airplane_crash.png)

## Why I built this

Aviation safety is one of those topics where the numbers feel heavy. Every row in this dataset is a real accident with real people on board, so I wanted the dashboard to be easy to read and to treat the data with respect. I set out to answer a few simple questions:

- Which routes and cities have recorded the most fatalities?
- Which operators appear most in the data?
- How are fatalities spread across regions?
- Is there a pattern in when crashes happen?

## What I found

**The scale.** The dataset records about **105K fatalities** in total across all the incidents.

**Aeroflot is the biggest outlier.** Among operators, Aeroflot sits well ahead of everyone else at roughly 7,000 fatalities. The next largest is the U.S. Air Force (military), at around 3,700, followed by Air France, American Airlines and Pan American. Operators with a long history and a large fleet naturally collect more incidents, so this is a count of events, not a safety ranking.

**Some routes stand out for the wrong reasons.** "Training" and "Test flight" are the top entries, which tells me a lot of the deadliest records aren't passenger routes at all. Of the named routes, Tenerife to Las Palmas and Tokyo to Osaka lead.

**Several of the highest-fatality cities are in Vietnam.** Saigon, Kham Duc, Phan Rang and Hoi An all appear near the top of the city chart. Combined with the military operators ranking so high, that points to wartime flying being a big part of the story. Beyond the top few cities, the line drops off fairly gradually.

## Tech Stack

| Layer | Tool | What I used it for |
|---|---|---|
| Data source | Excel (.xlsx) | The raw Airplane Crashes and Fatalities dataset |
| Data cleaning | Power Query (M) | Type fixes, fill-downs, splitting Location into City and Region, replacing blanks with 0, removing unused columns |
| Data modeling | Power BI Desktop | Calendar date table and the model behind the visuals |
| Calculations | DAX | Date table, helper columns, and measures such as Total Fatalities and Total Crashes |
| Visualization | Power BI | Column, bar and line charts, a map visual, KPI cards, and a Region slicer |
| Version control | Git and GitHub | Hosting the project files and this README |

## How it's built

**Tool:** Power BI

**Power Query (data cleaning)**
- Promoted headers and set proper data types for dates, counts and text
- Replaced blank values in Aboard, Fatalities and Ground with 0 so totals calculate correctly
- Filled down Operator, Route, Type and Location where the source left gaps
- Split the Location column on the comma into City and Region
- Split the date/time field into separate Date and Time columns
- Removed columns I didn't need (Summary, Registration, Flight #, cn/In)

**DAX (date table and helper columns)**
```dax
Calendar = CALENDARAUTO()

Weeknum = WEEKNUM('Calendar'[Date], 1)
Year    = FORMAT('Calendar'[Date], "yyyy")
Month   = FORMAT('Calendar'[Date], "mmmm")
```

**Visuals**
- Column chart: fatalities by route
- Column chart: fatalities by month
- Bar chart: fatalities by operator
- Map: fatalities by region
- Line chart: fatalities by city
- KPI cards and a Region slicer for filtering

## Data

Dataset: Airplane Crashes and Fatalities, obtained from the **Data Society**.
Source: *add dataset link here*

Columns used: Date, Time, Location (split into City and Region), Operator, Route, Type, Aboard, Fatalities, Ground.

## Limitations

- **Region is derived from the Location text.** I split the original Location field on commas, so some "regions" are really countries, cities or bodies of water. A cleaner geography lookup would improve the map.
- **Gaps were filled down.** Where Operator, Route, Type or Location were blank in the source, I filled them from the row above. That keeps the rows usable, but a few values may be assumed rather than recorded.
- **Counts reflect events in the dataset, not flight volume.** Operators and routes that fly more will show more incidents, so this isn't a safety comparison.

## Files

```
├── Airplane_Fatalities.pbix
├── data/
├── images/
│   └── dashboard.png
└── README.md
```

## About me

I'm Cider (Sokunbi Victor Oluwaseun), a data analyst working with Power BI, Excel, and Python. This is part of my #PowerBIPortfolioSeries.
If you have feedback or want to talk through the project, I'd love to hear from you on [LinkedIn](https://www.linkedin.com/in/victor-sokunbi-26217a22b/).
