# Mobile Phone Sales Dashboard (Power BI)

This is an interactive sales dashboard I built in Power BI Desktop. It takes a table of mobile phone sales and lets you explore it by month, city, brand, phone model, payment method and day of the week, all on a single page. The idea was to give a sales manager a quick answer to "what is selling, where, and how are customers paying?" without opening a spreadsheet.

## What is on the dashboard

**Headline cards (top row).** Four large numbers summarize the data. The first is total sales, about 68 million. The second is total quantity, about 2 thousand units, which matches the brand table (the five brands add up to roughly 1,670 units). The other two cards show 331 and 41K. These two are not labeled in my export, so check their titles in Power BI and update this section.

**Filters (slicers).** Four drop-down filters sit under the cards: Mobile Model, Payment Method, Brand and Day Name. A column of month buttons, January to December, runs down the left side. Clicking any of them re-filters every chart at once.

**Charts and tables:**

- **Total sales by City:** a map of India with a bubble per city. Bigger bubbles mean higher sales. The biggest bubbles are around Delhi and Mumbai. Other cities include Lucknow, Kanpur, Patna, Hyderabad, Chennai, Madurai and Coimbatore.
- **Total quantity by Day:** a line chart of units sold on each day of the month, with the lowest and highest points labeled. Values range from 35 up to 76.
- **Customer Ratings:** a funnel of ratings from 5 down to 1. Rating 4 has 22 responses, rating 3 has 13, rating 2 has 7 and rating 1 has 6.
- **Transactions by Payment Method:** a pie chart. Credit Card and Debit Card have 20 each (26.67%), UPI has 19 (25.33%) and Cash has 16 (21.33%). That is 75 transactions in the selected period.
- **Total sales by Mobile Model:** a bar chart of the top models. iPhone SE leads with 6.6M, then OnePlus Nord with 5.6M and Galaxy S21 with 5.5M.
- **Total sales by weekday:** an area chart ranking the days. Monday is highest at 12.0M, then Friday at 10.3M, and Wednesday is lowest at 8.7M.
- **Brand table:** total sales and quantity per brand.

| Brand | Total sales | Total quantity |
|---|---|---|
| Apple | 15,384,721 | 361 |
| OnePlus | 13,786,189 | 354 |
| Samsung | 14,519,881 | 327 |
| Vivo | 12,850,492 | 332 |
| Xiaomi | 11,740,018 | 298 |

## What the dashboard tells us

- Apple brings in the most money, even though OnePlus sold nearly as many units. Samsung is second in revenue.
- Sales are spread fairly evenly across the four payment methods, so no single method dominates.
- Mondays are the strongest sales day and the middle of the week is the weakest.
- Customers are mostly happy, with ratings of 4 and 5 making up the largest share.

## How to open it

1. Install Power BI Desktop (free, Windows only).
2. Open the `.pbix` file.
3. Use the month buttons and drop-downs to explore. Clicking a bar, slice or map bubble also filters the other charts.

A PDF export of the dashboard is included for anyone who does not have Power BI.

## Notes and things to improve

- The dashboard has Motorola branding, but Motorola does not appear in the brand table. If Motorola sales should be shown, that data needs to be added.
- The weekday chart is sorted by sales rather than Monday-to-Sunday order. That is useful for ranking, but it can look confusing at first glance.
- The model chart shows only three models, so it is a top-N view and not a full list.
- The map needs an internet connection to load the base map.

## Files

- `motorola_dashboard.pdf`: exported view of the dashboard
- The Power BI file (`.pbix`) and source data: add the names here
