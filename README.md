# King County house sales

A one-page Tableau dashboard about house sales in King County, Washington, the area around Seattle. It shows where the expensive homes are, how the average price moved each day and which kinds of homes sold.

![The house sales dashboard for February 2015](images/dashboard.png)

## What you can do

- **Pick a month, then a day** on the calendar. The rest of the page follows.
- **See prices on a map** of the county.
- **Compare total sales** by view and condition in the heatmap.
- **Narrow it down** by year built, living area, lot size and number of bedrooms.
- **See the spread** of prices, bathrooms and bedrooms.

## Open it

1. Download [`KingCountydashboard.twb`](KingCountydashboard.twb).
2. Open it in Tableau Desktop or Tableau Public.

The workbook holds the design, not the data. Tableau will ask for a spreadsheet called `HouseData.xlsx`, which isn't in this repo yet. It needs these columns: id, date, price, bedrooms, bathrooms, sqft living, sqft lot, floors, waterfront, view, condition, grade, year built, zipcode, latitude and longitude.
