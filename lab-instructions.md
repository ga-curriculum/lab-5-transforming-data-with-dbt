# Lab 05: Building Data Models With dbt

**Module:** Building Data Models With dbt  
**Duration:** 60 minutes  
**Difficulty:** Intermediate

---

## Learning Objectives

By completing this lab, you will be able to:
- Set up a dbt project with proper structure
- Create staging models that clean raw source data
- Build fact and dimension models with proper dependencies
- Write data quality tests using dbt's testing framework
- Generate and explore model documentation

---

## Prerequisites

Before starting this lab, ensure you have:
- [ ] Python 3.10+ installed
- [ ] Completed Lesson 5 practice problems
- [ ] dbt-core and dbt-duckdb installed (see requirements.txt)

---

## Scenario

**RetailPulse** has raw data from their e-commerce platform that needs to be modeled for analytics and ML use cases:

- **Raw tables:** customers, orders, order_items, products
- **Needs:** Clean staging models, a fact table for order analytics, dimension tables for customers and products

You'll build a dbt project that transforms this raw data into analytics-ready models.

---

## Part 1: Project Setup (10 minutes)

### Task 1.1: Initialize dbt Project

Create a new dbt project structure:

```bash
# Initialize project (if using dbt CLI)
dbt init retailpulse

# Or create the folder structure manually
mkdir -p retailpulse/{models/{staging,marts},seeds,tests,macros}
```

### Task 1.2: Configure dbt_project.yml

Create the project configuration:

```yaml
# dbt_project.yml
name: 'retailpulse'
version: '1.0.0'

profile: 'retailpulse'

model-paths: ["models"]
seed-paths: ["seeds"]
test-paths: ["tests"]
macro-paths: ["macros"]

models:
  retailpulse:
    staging:
      +materialized: view
    marts:
      +materialized: table
```

### Task 1.3: Load Seed Data

Copy the CSV files (customers.csv, orders.csv, products.csv, order_items.csv) to the `seeds/` folder and load them:

```bash
dbt seed
```

---

## Part 2: Staging Models (15 minutes)

### Task 2.1: Create Source Definition

Define your sources in `models/staging/sources.yml`:

```yaml
version: 2

sources:
  - name: raw
    description: Raw data from RetailPulse e-commerce platform
    tables:
      - name: customers
        description: Customer master data
      - name: orders
        description: Order transactions
      - name: products
        description: Product catalog
      - name: order_items
        description: Line items for each order
```

### Task 2.2: Create stg_customers.sql

Clean and standardize the customers data:

**Requirements:**
- Rename columns to snake_case
- Cast data types appropriately
- Lowercase email
- Add `loaded_at` timestamp

### Task 2.3: Create stg_orders.sql

Clean the orders data:

**Requirements:**
- Cast order_date to date type
- Cast total_amount to decimal
- Lowercase order_status
- Filter out test orders (if any)

### Task 2.4: Create stg_products.sql and stg_order_items.sql

Apply similar cleaning patterns to products and order items.

---

## Part 3: Dimension Models (15 minutes)

### Task 3.1: Create dim_customers.sql

Build a customer dimension with derived attributes:

**Requirements:**
- Include all customer attributes from staging
- Add `customer_segment` based on loyalty_tier
- Add `is_active` flag (last purchase within 90 days)
- Add `days_since_last_purchase`

```sql
-- models/marts/dim_customers.sql
-- TODO: Implement customer dimension
```

### Task 3.2: Create dim_products.sql

Build a product dimension:

**Requirements:**
- Include product attributes from staging
- Add `profit_margin` calculation
- Add `price_tier` (budget/standard/premium based on price)
- Filter to active products only

---

## Part 4: Fact Models (10 minutes)

### Task 4.1: Create fct_orders.sql

Build an order fact table:

**Requirements:**
- Join orders with order_items to get item counts
- Include customer_id and order metrics
- Calculate `total_items` and `total_discount`
- Only include completed orders

### Task 4.2: Create fct_daily_revenue.sql

Build a daily revenue summary:

**Requirements:**
- Aggregate orders by date
- Calculate: order_count, total_revenue, avg_order_value
- Include only completed orders

---

## Part 5: Tests and Documentation (10 minutes)

### Task 5.1: Add Schema Tests

Create `models/marts/schema.yml` with tests:

```yaml
version: 2

models:
  - name: fct_orders
    description: Order fact table for analytics
    columns:
      - name: order_id
        tests:
          - unique
          - not_null
      # TODO: Add more column tests
  
  - name: dim_customers
    description: Customer dimension
    columns:
      - name: customer_id
        tests:
          - unique
          - not_null
      # TODO: Add more column tests
```

### Task 5.2: Run Tests

```bash
dbt test
```

### Task 5.3: Generate Documentation

```bash
dbt docs generate
dbt docs serve
```

Explore the generated DAG and model documentation.

---

## Deliverables

By the end of this lab, you should have:

1. **dbt project structure** with models/, seeds/, tests/
2. **4 staging models:** stg_customers, stg_orders, stg_products, stg_order_items
3. **2 dimension models:** dim_customers, dim_products
4. **2 fact models:** fct_orders, fct_daily_revenue
5. **Schema tests** for key columns
6. **Generated documentation**

---

## Project Structure

```
retailpulse/
├── dbt_project.yml
├── profiles.yml (or use environment)
├── seeds/
│   ├── customers.csv
│   ├── orders.csv
│   ├── products.csv
│   └── order_items.csv
├── models/
│   ├── staging/
│   │   ├── sources.yml
│   │   ├── stg_customers.sql
│   │   ├── stg_orders.sql
│   │   ├── stg_products.sql
│   │   └── stg_order_items.sql
│   └── marts/
│       ├── schema.yml
│       ├── dim_customers.sql
│       ├── dim_products.sql
│       ├── fct_orders.sql
│       └── fct_daily_revenue.sql
└── tests/
```

---

## Submission Checklist

- [ ] dbt project initializes without errors
- [ ] All staging models build successfully
- [ ] All dimension models build successfully
- [ ] All fact models build successfully
- [ ] Tests pass (dbt test)
- [ ] Documentation generates (dbt docs generate)

---

## Grading Rubric

| Criteria | Does Not Meet | Meets Expectations | Exceeds Expectations |
|----------|--------------|-------------------|---------------------|
| Staging Models | Missing or incorrect | 4 models with proper cleaning | Includes data quality filters |
| Dimension Models | Missing or incorrect | 2 models with derived attrs | SCD logic or advanced features |
| Fact Models | Missing or incorrect | 2 models with aggregations | Multiple grain options |
| Tests | No tests | Basic unique/not_null tests | Relationships + custom tests |
| Documentation | None | Basic descriptions | Detailed column descriptions |

---

## Hints

- Use `dbt run --select staging` to run only staging models
- Use `dbt run --select +fct_orders` to run fct_orders and all upstream
- Check the DAG in docs to verify dependencies
- If using DuckDB, data persists in a local file

---

## Extension Challenges (Optional)

1. **Add incremental logic** to fct_orders for efficiency
2. **Create a mart** that joins facts and dimensions for a specific use case
3. **Add custom tests** (e.g., order total must match sum of line items)
4. **Create macros** for repeated logic (e.g., date formatting)
5. **Add exposure** definitions for downstream ML models
