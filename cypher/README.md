# 🔎 Cypher Queries

This folder contains the **Cypher scripts used to build, validate, and analyze the Neo4j graph**.

The files are numbered according to the recommended execution order, starting with database preparation and progressing toward more advanced analytical queries.

## 📁 Query Files

| File | Purpose |
|---|---|
| `01_constraints.cypher` | Creates uniqueness constraints for the main graph entities |
| `02_load_nodes.cypher` | Loads CSV data and creates the graph nodes |
| `03_create_relationships.cypher` | Connects customers, orders, products, categories, and regions |
| `04_data_quality.cypher` | Checks duplicates, missing relationships, and invalid data |
| `05_sales_analysis.cypher` | Analyzes revenue, sales volume, categories, and regions |
| `06_customer_behavior.cypher` | Explores spending, repeat purchases, and customer behavior |
| `07_product_affinity.cypher` | Identifies products and categories frequently purchased together |
| `08_recommendations.cypher` | Explores graph-based product recommendation opportunities |

## 🧭 Analysis Flow

The scripts follow the complete analytical process:

`Constraints → Nodes → Relationships → Data Quality → Sales → Customer Behavior → Product Affinity → Recommendations`

This organization makes the project easier to reproduce and shows how the graph evolves from raw CSV files into a data analytics solution.
