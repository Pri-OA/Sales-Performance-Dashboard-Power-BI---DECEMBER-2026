# Sales-Performance-Dashboard-Power-BI---NOV-2025---DEC-2026
A Power BI project that models sales, targets and seller performance in a star schema and reports revenue, growth and target achievement with DAX time-intelligence measures. > **Data note:** The dataset is a sample dataset used for learning and portfolio purposes. It is not real company data.

## Business Questions
- How is revenue trending month over month, week over week and year over year?
- Which sellers, managers, products and segments drive revenue?
- How does actual revenue compare with target, and where is the gap?

## Data model
### Star schema with fact and dimension tables:
#### Table	Type	#### Purpose
- `fSales`	Fact	Invoice lines: date, invoice, product, seller, quantity, unit value, total
- `fTarget`	Fact	Revenue target by seller and date
- `dCalendar`	Dimension	Date, year, month, month name, week of year
- `dProduct`	Dimension	Product, product group, product segment
- `dVendors`	Dimension	Seller, supervisor, manager, sales team
- `dManagers`	Dimension	Manager list
- `dPermissions`	Security	User-to-manager mapping used for row-level security

- Relationships are many-to-one from the fact tables to the dimensions. `dVendors` links to `dManagers`, and `dPermissions` links to `dManagers`.

## Scope of the data
- About 259,000 sales lines and 52,000 invoices
- 774 products, 12 sellers, 2 managers
-January 2021 to March 2023 (2023 is a partial year)

### Row-level security
Row-level security is set up so users see only the data for their own manager scope, using the `dPermissions` table (user-to-manager mapping). [Adjust this wording to match how your roles are defined in Modeling > Manage roles.]

### DAX measures
The model has about 30 measures in one measures table, including:
#### Core: 
- Total Revenue (`UnityValue × Quantity`)
- Items Sold
- Total Invoices
- Average Ticket
  
### Time intelligence: 
- previous-month revenue
- MoM and % MoM
- YoY and same period last year
- week over week

#### Targets: Total Target, Variance to Target, Target Achievement %, plus colour and tooltip helpers for conditional formatting
Filter-context examples: `ALL`, `ALLSELECTED`, `FILTER`, `SUMMARIZE` and `VAR` patterns

## Skills demonstrated
- Power BI Desktop
- DAX, data modelling (star schema)
- time intelligence
- KPI and target reporting
- row-level security
- conditional formatting

## How to open
- Download the `.pbix` file from this repository: 
- Open it in Power BI Desktop.


## Author
Prince Owusu Agyare 
- https://www.linkedin.com/in/prince-o-agyare-data-bi-reporting-analyst/
