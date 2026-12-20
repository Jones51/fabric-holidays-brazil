# Brazilian Holidays and Business Days with Microsoft Fabric

An end-to-end analytics project: raw data in a Fabric Lakehouse, exploration and transformation with PySpark, a Direct Lake semantic model, and a Power BI report versioned as code (PBIP).

**How many business days does Brazil lose to national holidays each year?** Since 2024 the country has 10 national holidays every year, but only 6 to 9 of them fall on a weekday.

## Business problem

The number of business days in a year depends on which national holidays fall on a weekday, and that changes with the calendar. The goal is to count national holidays and business days per year in one governed model, so that any report reads the same numbers.

![Dashboard](images/dashboard.png)

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.png">
  <img alt="The public holidays table in the Lakehouse feeds an exploration notebook and a transformation notebook in PySpark. The transformation writes the gold holidays and date tables, which feed a Direct Lake semantic model and the Power BI report." src="docs/diagrams/architecture.png" width="100%">
</picture>

## Results

What changes from year to year is the calendar, not the number of holidays.

| Year | National holidays | On weekdays | On weekends | Business days |
|---|---|---|---|---|
| 2024 | 10 | 6 | 4 | 256 |
| 2025 | 10 | 6 | 4 | 255 |
| 2026 | 10 | 9 | 1 | 252 |
| 2027 | 10 | 7 | 3 | 254 |
| 2028 | 10 | 9 | 1 | 251 |

## From finding to decision

| Finding in the data | Decision |
|---|---|
| The source covers 38 country values, up to the year 2098 | Keep only Brazil, from 2020 to 2030, in a separate gold table |
| `date` is a timestamp with no time part | Convert it to `date` |
| Carnival, Ash Wednesday, Easter, and Corpus Christi are listed with the national holidays | Keep the rows, but flag them as not national |
| Black Awareness Day (November 20), a national holiday since 2024, is missing | Add it from 2024 on |
| Holidays on the same date are merged into one name, such as "Páscoa, Tiradentes" in 2030 | Check each name separately before classifying |

The country filter and the business rules live in the transformation notebook, not in the report. They are written once, versioned, and shared by anything that reads the gold tables. The semantic model holds only the relationship and the measures.

## Data quality

The transformation notebook validates the data **before** writing. It stops if the table is empty, has null or duplicate dates, or contains a holiday name that has not been classified.

## Semantic model

A date table related to the holidays table, with four DAX measures: `National Holidays`, `Weekday National Holidays`, `Weekend National Holidays`, and `Business Days`.

![Semantic model](images/semantic-model.png)

## Known limitations

- State and city holidays are not included, and optional days off are not deducted from business days.
- The source is a rule-generated calendar. Holidays created by future laws need to be added to the transformation notebook.
- The report has a live connection to the author's Fabric workspace, so it does not open with data until you point it to your own (step 5 below).

## Run it in Fabric

1. In a Fabric workspace, create a Lakehouse with schemas enabled and load the *Public holidays* sample as `dbo.publicholidays`.
2. Import the notebooks, attach the Lakehouse, and replace `joao_lakehouse` with its name.
3. Run `01_eda_public_holidays`, then `02_transform_holidays_brazil`.
4. Create a semantic model with the two `gold` tables. Use the TMDL files as the reference for the relationship and the measures.
5. In `powerbi/rpt_holidays_brazil.Report/definition.pbir`, change the connection to your workspace and model, then open the `.pbip` file in Power BI Desktop.

## Project layout

```text
.
├── notebooks/   # 01 EDA and 02 transformation (PySpark)
├── powerbi/     # rpt_holidays_brazil (PBIP report) and sm_holidays_brazil (model in TMDL)
├── docs/diagrams/  # architecture diagram, light and dark
└── images/      # screenshots
```

Data: public holidays sample dataset provided with Microsoft Fabric.
