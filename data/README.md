# 📊 Data

This folder contains the **synthetic datasets** used to build the e-commerce graph in Neo4j.

The data represents a fictional e-commerce environment where customers place orders, orders contain products, products belong to categories, and customers are associated with geographic regions.

## 📁 Datasets

| File | Description |
|---|---|
| `customers.csv` | Customer identifiers, age groups, segments, and regions |
| `orders.csv` | Orders placed by customers and their respective dates |
| `order_items.csv` | Products included in each order, including quantity and unit price |
| `products.csv` | Product information, prices, and category references |
| `categories.csv` | Product categories used to organize the catalog |
| `regions.csv` | Geographic regions associated with customers |

## 🔗 How the Data Connects

The CSV files are connected through unique identifiers such as `customer_id`, `order_id`, `product_id`, `category_id`, and `region_id`.

These connections are later transformed into nodes and relationships in Neo4j:

`Customer → Order → Product → Category`

`Customer → Region`

This structure allows traditional transactional data to be explored as a connected graph.

> **Data Privacy:** All datasets in this project are synthetic and were created exclusively for educational and portfolio purposes. They do not contain real customer, company, or commercial data.
