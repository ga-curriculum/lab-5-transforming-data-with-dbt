# Instructor Guide: Lab 05 - Building Data Models With dbt

**Module:** Building Data Models With dbt  
**Lab Duration:** 60 minutes  
**Prep Time:** 15 minutes

---

## Overview

This lab has students build a complete data modeling layer using dbt patterns. Two approaches are available:

1. **Notebook approach (recommended):** Uses DuckDB to simulate dbt in a notebook
2. **Full dbt CLI:** Requires dbt-core and dbt-duckdb installation

The notebook approach is recommended for bootcamp settings as it avoids CLI setup complexity.

---

## Pre-Lab Setup

### Datasets Required

Ensure these files are in `datasets/`:
- `customers.csv` (from Week 1)
- `orders.csv` (new - 30 orders)
- `products.csv` (new - 15 products)
- `order_items.csv` (new - 35 line items)

### For Notebook Approach

```bash
pip install duckdb pandas
```

### For Full dbt Approach (Optional)

```bash
pip install dbt-core dbt-duckdb
dbt init retailpulse
```

---

## Timing Breakdown

| Part | Duration | Focus |
|------|----------|-------|
| Part 1: Setup | 10 min | Load data, explore raw tables |
| Part 2: Staging | 15 min | 4 staging views with cleaning |
| Part 3: Dimensions | 15 min | dim_customers, dim_products |
| Part 4: Facts | 10 min | fct_orders, fct_daily_revenue |
| Part 5: Tests | 10 min | Data quality assertions |

---

## Key Concepts to Reinforce

### Model Layers

| Layer | Purpose | Materialization |
|-------|---------|-----------------|
| Staging (stg_) | Clean raw data, 1:1 with sources | VIEW |
| Dimension (dim_) | Entity attributes, descriptive | TABLE |
| Fact (fct_) | Metrics, events, transactions | TABLE |

### Why Views for Staging?

- Always reflect current source data
- No storage cost
- Fast to create
- Staging models are stepping stones, not destinations

### Why Tables for Marts?

- Pre-computed for query performance
- Dashboards and ML pipelines read frequently
- Acceptable staleness (refreshed on schedule)

---

## Part-by-Part Teaching Notes

### Part 1: Setup (10 min)

**Key Points:**
- Raw data is messy - that's why we stage it
- Explore data types, nulls, inconsistencies

**Demo Questions:**
```sql
-- What data types did DuckDB infer?
DESCRIBE raw_orders;

-- Any null values?
SELECT COUNT(*) - COUNT(customer_id) AS null_customers FROM raw_orders;
```

### Part 2: Staging Models (15 min)

**Key Transformations:**

| Model | Key Transformations |
|-------|---------------------|
| stg_customers | Lowercase email, cast dates |
| stg_orders | Cast amounts to DECIMAL, lowercase status |
| stg_products | Cast booleans, add loaded_at |
| stg_order_items | Calculate line_total |

**Teaching Tip:**
> "Staging models should be boring. Save the interesting logic for marts."

**Common Mistakes:**
- Adding business logic in staging (too early)
- Forgetting to handle nulls
- Not using consistent naming

### Part 3: Dimension Models (15 min)

**dim_customers Requirements:**
- Join with orders to get actual last_order_date
- Derive `customer_segment` from loyalty_tier
- Calculate `is_active` (ordered in last 90 days)

**dim_products Requirements:**
- Calculate `profit_margin_pct`
- Derive `price_tier` (budget/standard/premium)
- Filter to active products only

**Teaching Tip:**
> "Dimensions answer 'who', 'what', 'where'. Facts answer 'how many', 'how much'."

### Part 4: Fact Models (10 min)

**fct_orders Requirements:**
- Join with order_items for item-level aggregates
- Filter to completed orders only
- Include total_items, total_discount

**fct_daily_revenue Requirements:**
- Aggregate fct_orders by date
- Calculate order_count, total_revenue, avg_order_value

**Key Insight:**
> "fct_orders is at order grain. fct_daily_revenue is at day grain. Same data, different questions."

### Part 5: Tests (10 min)

**Implement These Tests:**

| Test | SQL Pattern |
|------|-------------|
| unique | `GROUP BY col HAVING COUNT(*) > 1` |
| not_null | `WHERE col IS NULL` |
| accepted_range | `WHERE col < min OR col > max` |
| relationships | `LEFT JOIN ... WHERE fk IS NULL` |

**Discussion:**
> "Tests are documentation that runs. They tell future-you what you expected."

---

## Expected Results

### Row Counts

| Model | Expected Rows |
|-------|---------------|
| stg_customers | 50 |
| stg_orders | 30 |
| stg_products | 15 |
| stg_order_items | 35 |
| dim_customers | 50 |
| dim_products | 14 (1 inactive filtered) |
| fct_orders | 22 (completed only) |
| fct_daily_revenue | ~20 (unique dates) |

### Key Metrics

After building fct_daily_revenue:
- Total revenue: ~$3,500-4,000
- Average order value: ~$150-180
- Orders per day: 1-2

---

## Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| "Table not found" | Model not created yet | Check execution order |
| Wrong row counts | Missing WHERE clause | Verify filter conditions |
| Type errors | Implicit casting | Explicit CAST() |
| Join issues | Mismatched keys | Check join conditions |

---

## dbt Equivalents

For students asking about "real dbt":

| Notebook Pattern | dbt Equivalent |
|------------------|----------------|
| `CREATE VIEW` | `materialized='view'` in config |
| `CREATE TABLE` | `materialized='table'` in config |
| Raw table name | `{{ source('raw', 'orders') }}` |
| View/table name | `{{ ref('stg_orders') }}` |
| Test SQL | schema.yml test definitions |

---

## Extension Discussion

If time permits:

1. **Incremental models:** How would you handle 10M orders?
2. **Snapshots:** How to track dimension changes over time?
3. **Exposures:** How to document downstream consumers?
4. **Macros:** How to avoid repeating transformation logic?

---

## Grading Notes

**Meets Expectations:**
- All 8 models created and queryable
- Correct row counts after filtering
- Basic tests pass

**Exceeds Expectations:**
- Clean, readable SQL
- Appropriate derived columns
- All tests implemented and passing
- Documentation comments

---

## Post-Lab Wrap-up

Key takeaways:
1. Staging models clean; mart models transform
2. Dimensions describe; facts measure
3. Tests are essential, not optional
4. Naming conventions matter for maintainability

**Preview next lesson:**
> "Now we have clean, tested models. Next, we'll see how to process massive datasets with Spark when these tables grow to billions of rows."
