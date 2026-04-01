# 📊 Superstore Sales Dashboard

An end-to-end data analysis and visualization project built on the Superstore dataset. It covers data extraction from a PostgreSQL database, exploratory analysis and feature engineering in a Jupyter notebook, and an interactive Streamlit dashboard for business insights.

---

## 🗂️ Project Structure

```
├── S1-Brief-3.ipynb          # Data analysis & preparation notebook
├── streamlit-dashboard.py    # Streamlit dashboard application
├── superstore_data.csv       # Exported dataset used by the dashboard
└── README.md
```

---

## 📋 Prerequisites

- Python 3.8+
- PostgreSQL with the `superstore_db` database loaded
- The following Python libraries:

```
pandas
sqlalchemy
psycopg2-binary
matplotlib
seaborn
streamlit
```

Install all dependencies at once:

```bash
pip install pandas sqlalchemy psycopg2-binary matplotlib seaborn streamlit
```

---

## 🗄️ Database Setup

The notebook connects to a local PostgreSQL instance. Make sure the following tables exist in your `superstore_db` database:

| Table       | Key Columns                                                                 |
|-------------|-----------------------------------------------------------------------------|
| `orders`    | `order_id`, `order_date`, `ship_date`, `ship_mode`, `year`, `month`, `quarter`, `delivery_days`, `product_name`, `customer_id` |
| `products`  | `product_name`, `sales`, `category`, `sub_category`, `cost`, `taux_profit`, `marge` |
| `customers` | `customer_id`, ...                                                          |
| `regions`   | `id_region`, `region_name`, `customer_id`, `state`, `city`, `postal_code`  |

Update the connection string in the notebook if your credentials differ:

```python
engine = create_engine(
    "postgresql+psycopg2://<user>:<password>@localhost:5432/superstore_db",
    connect_args={'client_encoding': 'utf8'}
)
```

---

## 📓 Notebook — `S1-Brief-3.ipynb`

The notebook is organized in three main sections:

### 1. PostgreSQL Connection
Connects to the database using SQLAlchemy and loads the four core tables into pandas DataFrames. Dates (`order_date`, `ship_date`) are parsed as proper datetime objects.

### 2. Data Preparation & Key Metrics
- **Total Sales** aggregated by product, region, and category
- **Profit Margin** computed as `(marge / sales) * 100` — overall margin is ~30.7%
- **Descriptive statistics** on sales and margin distributions

### 3. Feature Engineering & Aggregations
- `year_month` column derived from `order_date` for time-series analysis
- `profit_ratio` column added to the orders table
- Data aggregated for charts: monthly sales trends, sales by region, top products, regional distribution
- Final merged dataset exported to `orders_full_dashboard.csv` for use by the Streamlit app

---

## 🚀 Running the Dashboard

Make sure `orders_full_dashboard.csv` is in the same directory as `streamlit-dashboard.py`, then run:

```bash
streamlit run streamlit-dashboard.py
```

The app will open automatically in your browser at `http://localhost:8501`.

---

## 📈 Dashboard Features

### Sidebar Filters
Filter all charts and KPIs simultaneously by:
- **Region**
- **Year**
- **Ship Mode**

### KPI Cards
| Metric | Description |
|---|---|
| Total Sales | Sum of sales for filtered data |
| Total Orders | Count of unique order IDs |
| Average Profit Ratio | Mean profit ratio across filtered orders |

### Charts

- **Sales by Region** — Bar chart comparing total revenue per region
- **Sales Trend by Month** — Line chart showing monthly sales evolution over time
- **Top 10 Products** — Bar chart of the highest-revenue products
- **Sales Distribution by Region** — Pie chart showing each region's share of total sales

---

## 📁 Output File

The notebook exports `superstore_data.csv`, a denormalized table merging orders, products, and regions. This file is the single data source for the Streamlit dashboard.

---

## 🔧 Customization

- **Adding new filters**: Extend the sidebar section in `streamlit-dashboard.py` following the existing `multiselect` pattern and apply the filter to `df_filtered`.
- **Adding new charts**: Use `df_filtered` as the base DataFrame and append new `st.subheader` + `fig/ax` blocks.
- **Changing the database**: Update the SQLAlchemy connection string in the notebook and re-export the CSV.