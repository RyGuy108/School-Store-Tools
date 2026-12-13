# DECA School Store Tools

Small Streamlit apps that accompany [Running and Scaling a DECA-Ready School Store](Running%20and%20Scaling%20a%20DECA-Ready%20School%20Store.pdf). The store tools forecast sales, flag low inventory, and build a profit and loss statement. Two separate apps cover personal budgeting and savings goals.

## Screenshots

These were captured from the apps running locally with Streamlit. The sales CSVs used as input are in [docs/](docs/).

![Forecast tool after uploading eight weeks of sales: weekly trend for one SKU, restock suggestion and a low stock warning](docs/images/deca_forecast.png)

1. **Upload:** `docs/sample_sales.csv` (200 rows, 5 SKUs) is loaded and the app confirms the record and product counts.
2. **Weekly trend:** sales for the selected SKU are summed by week and charted.
3. **Forecast:** the average of the last four weeks (46 units) times a 1.5x buffer gives the suggested restock of 69 units.
4. **Coverage check:** with 25 units on hand the app estimates 0.5 weeks of coverage and warns that stock is low.

![Multi-school inventory dashboard for store LHS01 after one week of sales](docs/images/deca_dashboard.png)

1. **Store ID and upload:** the sidebar takes a store ID (`LHS01`) and a sales CSV, which are saved as that store's local CSV files.
2. **Inventory status:** starting stock minus units sold; cells under 10 are shaded red and the last column flags items at or below their reorder threshold.
3. **Reorder suggestions:** only the flagged items (Notebook and Water Bottle) with their reorder quantities.
4. **Top sellers and revenue:** units sold per SKU, ranked, and total revenue from units sold times price ($368.00).

![P&L statement generator with two revenue sources and three expense categories](docs/images/deca_pnl.png)

1. **Revenue breakdown:** each named revenue source and its amount, entered in the form above.
2. **Expense breakdown:** each expense category and its amount.
3. **Totals:** total revenue, total expenses and net profit ($2,800 - $2,010 = $790).
4. **Result message:** the app reports a profit, a loss or break even based on the net figure.

![Student budget planner summary for a $900 monthly income](docs/images/deca_budget.png)

1. **Expense table:** each category with its amount and its share of income.
2. **Chart:** a bar chart of the same amounts.
3. **Monthly summary:** income, total expenses and the remaining balance ($135, 15% of income).
4. **Status:** the app says whether the month is over budget, even or saving money.

To reproduce, run `python -m streamlit run <file>.py` for each tool and enter the values shown (upload `docs/sample_sales.csv` to the forecast tool and `docs/sample_week_sales.csv` to the dashboard). The inventory dashboard uses `Styler.applymap`, which pandas 3 removed, so these were taken with pandas 2.3.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install streamlit pandas numpy
python -m streamlit run inventory_forecast_tool.py
```

Run the same command with a different `.py` file to open another tool. The forecast and inventory apps accept sales CSVs with `Date`, `SKU`, and `Quantity Sold` columns. The [inventory dashboard](multi_school_inventory_dashboard.py) uses a store ID to keep separate local CSV files for each store.
