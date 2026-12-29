# Production Dashboard Guide

## Dashboard purpose

This Excel dashboard summarizes production activity and cost across product types, managers, and time periods.

## Interactive filters

The visible dashboard includes four slicers:

- Region: North, South, and West
- Gender: Female, Male, and Unknown
- Age Group: A1, A2, and A3
- Quarters: Qtr1, Qtr2, Qtr3, and Qtr4

The slicers allow the report to be explored across the selected demographic, geographic, and time dimensions.

## Visuals

| Visual | What it displays |
|---|---|
| Total Production Cost by Product Type | Total production cost for Automobiles, Electronics, Furniture, and Machinery |
| Number of Tasks by Manager | Task counts grouped by manager |
| Total Units Produced by Year/Month | Production output trend across months and years |
| Average Production Cost Per Unit by Production Type | Average unit cost compared across product types |

## Suggested analysis workflow

1. Compare total production cost across product types.
2. Review monthly units produced to identify changes in output.
3. Compare task counts across managers.
4. Examine average cost per unit alongside total production cost.
5. Apply slicers to compare selected regions, demographics, and quarters.

## Repository files

- `dashboard/Production_Performance_Dashboard.xlsx`: dashboard workbook.
- `data/Production_Source_Uncleaned.xlsx`: source workbook supplied with the project.
- `assets/production-dashboard-preview.png`: screenshot of the dashboard.

## Validation checklist

Before presenting results:
- Confirm the exact definition of production cost and average cost per unit.
- Verify that the monthly trend uses the intended date field and sort order.
- Check the pivot-table source ranges and refresh behavior.
- Confirm how slicer selections affect each visual.
- Document the actual data-cleaning steps instead of assuming them from the source filename.
