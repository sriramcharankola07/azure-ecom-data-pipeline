Data dictionary: retail sales source files
Source
System: e-commerce order system (simulated), daily CSV extract
File pattern: sales_day_<n>.csv, one file per business day, UTF-8, comma-separated, header row
Arrival: ADLS ecom/retail_sales/landing/ (manual upload first, Azure Data Factory later)
Volume: ~200,000 rows per file (~12-16 MB).
Business key: sale_id (one sale per id; the same id can arrive again as an update or cancellation)
Columns
Column	Source type	Target type (silver)	Nullable	Description	Example
sale_id	string	string	No	Unique sale identifier (business key)	S0000123
sale_date	string	date	No	Business date of the sale, expected yyyy-MM-dd	2026-12-01
product	string	string	No	Product name	Zentra Wireless Mouse
category	string	string	No	Product category (Electronics, Fashion, Home & Kitchen, Fitness, Books)	Electronics
quantity	string	int	No	Units sold, must be > 0	2
unit_price	string	decimal(10,2)	No	Price per unit in INR, must be > 0	799.00
store_id	string	string	Yes	Store that made the sale. Added from day 3	ST-BLR-01
discount_pct	string	int	Yes	Discount percentage 0-100. Added from day 3	10
record_status	string	string	Yes	ACTIVE or CANCELLED. Added from day 3; CANCELLED = delete	ACTIVE
Derived columns (silver)
Column	Rule
total_amount	quantity * unit_price * (1 - coalesce(discount_pct, 0) / 100)
Known data quality issues
Issue	Files	Handling (planned)
Exact duplicate rows	1, 2	Deduplicate on all columns / latest per sale_id
Same sale_id re-sent with changed values	2, 3	Treat as update (MERGE on sale_id)
Null product, category or quantity	1, 2	Quarantine
Non-numeric quantity or unit_price	2	Quarantine after failed cast
Dates as MM/dd/yyyy or with a time	2, 3	Standardise to date
Negative quantity	2	Business-rule failure, quarantine
Untrimmed or wrong-case text	3	trim() and standard casing
New columns (schema change)	3	Auto Loader schema evolution
record_status = CANCELLED	3	Delete or soft-delete in silver
Late-arriving sales (older sale_date)	3	Recalculate gold aggregates for affected dates
Corrupted rows (missing columns)	3	Rescued data / quarantine
Exact planted counts: see data_issues_manifest.md delivered with the source files.
