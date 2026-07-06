# JCars Logistics Power BI Dashboard

## Project Objective

JCars Logistics needed a way to track and analyze their car sales and delivery performance across different regions in Kenya. This project involved importing their raw sales data into a cloud PostgreSQL database (Aiven), cleaning and preparing the data, and building an interactive Power BI dashboard to help management make informed decisions on sales, logistics, and profitability.

## Importing the Data into Aiven

1. Created a PostgreSQL service on Aiven and retrieved the connection details (host, port, database name, username, password) along with the CA certificate required for SSL.
2. Connected to the Aiven instance using DBeaver, configuring the connection with SSL mode set to `require` and the downloaded CA certificate loaded under the SSL tab.
3. Used DBeaver's Import Data wizard to load the raw CSV file directly into a new table (`jcars`) in the `public` schema, preserving all columns as text so that no rows would be rejected due to formatting issues in the source file.
4. Verified the import by querying the table and confirming all 276 rows had loaded successfully.
5. During cleaning, some VM instability caused progress to be lost partway through the Power Query cleaning process. To keep the project on schedule, a Python script was written to handle the bulk of the cleaning on the raw data, covering:
   - Standardizing categorical values (car make, region, fuel type, transmission, payment method, payment status, delivery status) to remove typos and inconsistent casing
   - Parsing mixed date formats, including plain-text dates and Excel serial date numbers, into a consistent date format
   - Converting currency values stored as text (with symbols and commas) into numeric values
   - Removing invalid entries such as out-of-range values, negative amounts, and zero values in cost and price columns
   - Cleaning inconsistent entries in the lead source, color, county, and city columns
6. The cleaned dataset was imported into a second table (`jcars_clean`) in the same Aiven database, which is the table connected to Power BI.

## Connecting Power BI to the Database

1. In Power BI Desktop, used **Get Data → PostgreSQL database** and entered the Aiven host and port in the format `host:port`, with the database name `defaultdb`.
2. Selected **Database** authentication and entered the Aiven username and password.
3. Power BI initially failed to connect due to an SSL certificate trust issue, since Aiven uses its own certificate authority. This was resolved by importing the Aiven CA certificate into the Windows Trusted Root Certification Authorities store via the Certificate Manager, after which the connection succeeded.
4. Selected the `jcars_clean` table in the Navigator and loaded it into Power BI, renaming the query to `Jcars` for simplicity when writing measures.
5. Reviewed column data types in Power Query (dates, whole numbers, decimals) and adjusted a few columns that were still set to Fixed Decimal Number to avoid floating-point display issues.

## Measures and Calculations

The following DAX measures were created to support the dashboard:

| Measure | Formula | Purpose |
|---|---|---|
| Total Revenue | `SUM(Jcars[revenue])` | Total sales revenue |
| Total Units Sold | `SUM(Jcars[units_sold])` | Total cars sold |
| Total Orders | `COUNTROWS(Jcars)` | Number of orders processed |
| Total Cost | `SUMX(Jcars, Jcars[unit_cost] * Jcars[units_sold])` | Total cost of goods sold |
| Gross Profit | `[Total Revenue] - [Total Cost]` | Profit before other expenses |
| Gross Profit Margin % | `DIVIDE([Gross Profit], [Total Revenue], 0)` | Profit as a percentage of revenue |
| Avg Delivery Days | `AVERAGEX(Jcars, DATEDIFF(Jcars[order_date], Jcars[delivery_date], DAY))` | Average time to deliver an order |
| Avg Customer Rating | `AVERAGE(Jcars[customer_rating])` | Average customer satisfaction score |
| Return Rate % | `DIVIDE(CALCULATE(COUNTROWS(Jcars), Jcars[returned]="Yes"), [Total Orders], 0)` | Proportion of orders returned |

## Visuals Included in the Dashboard

- KPI cards for Total Revenue, Total Units Sold, Total Orders, Gross Profit, Average Delivery Days, and Average Customer Rating
- A map visual showing total revenue by county across Kenya
- A ranking bar chart showing total revenue by car make
- A line chart showing the monthly trend of revenue and units sold
- A clustered column chart comparing total revenue, total cost, and gross profit by branch
- Slicers for order date, region, branch, car make, vehicle type, and payment status

## Key Insights

1. Toyota is the strongest performing make, accounting for 117 of 393 units sold and KSh 708 million in revenue, more than the next two makes combined.
2. Central and Rift Valley are the strongest-performing regions, together contributing over KSh 674 million in revenue, while Mt Kenya region lags significantly behind at roughly KSh 25 million.
3. Thika Yard is the top-performing branch by revenue at approximately KSh 314 million, almost double that of the second-highest branch, Nairobi HQ.
4. M-Pesa is the leading payment method by revenue at KSh 488 million, ahead of bank transfer and cash, showing strong reliance on mobile money even for high-value purchases.
5. Delivery performance shows some weaknesses: of 242 orders, 33 were cancelled and 17 were delayed, meaning about one in five orders experienced a delivery issue.
6. Faith Achieng is the top sales representative by revenue, generating approximately KSh 282 million from 39 units sold.
7. The return rate across the dataset is notably high at around 33%, which is worth investigating further.

## Recommendations

1. Investigate the high return rate to determine whether it is concentrated around specific car makes, branches, or sales representatives, and address the underlying cause.
2. Consider investing in stronger sales and marketing presence in the Mt Kenya region, given how far it lags behind other regions in revenue.
3. Review logistics operations at the branches with the highest cancellation and delay rates, particularly Thika Yard and Nairobi HQ, to improve delivery reliability.

## Screenshots

All screenshots are found in the screenshots folder.