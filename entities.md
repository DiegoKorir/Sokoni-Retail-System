# Mission
The Sokoni Retail database keeps records of products, categories, customers, orders and the staff who process them so that every order can be traced to its customer, product and processor and stock levels stay accurate, and supports online ordering, order-status tracking and reporting.

# Objectives
Store every product with its unique product code, name, description, unit price in KES and quantity in stock, and link each product to exactly one category.
Store every category with its name and short description, and show all the products in a given category.
Store every customer with a unique customer ID, full name, email address and phone number.
Record every order with its unique order number, date, status, quantity ordered, the one customer who placed it and the one product ordered.
Record the one staff member who processed each order, and show all the orders processed by a given staff member.
Show a customer's order history, and show how many units of each product are currently in stock.

## Entities and Attributes

### Category
| Attribute | Key | Notes |
|---|---|---|
| **category_id** | **PK** | Unique identifier|
| name | | e.g. Electronics, Unga & Cereals, Household Goods |
| description | | Short description |

### Product
| Attribute | Key | Notes |
|---|---|---|
| **product_code** | **PK** | Unique product code |
| name | | |
| description | | |
| unit_price_kes | | Price in Kenya Shillings (KES) |
| quantity_in_stock | | Quantity currently in stock |
| category_id | FK | References Category |

### Customer
| Attribute | Key | Notes |
|---|---|---|
| **customer_id** | **PK** | Unique customer ID |
| full_name | | |
| email | | |
| phone | | Format 07XX XXX XXX |

### Staff
| Attribute | Key | Notes |
|---|---|---|
| **staff_id** | **PK** | Unique staff ID |
| name | | |
| role | | e.g. Cashier, M-Pesa Reconciliation Clerk, Warehouse Attendant |

### Order
| Attribute | Key | Notes |
|---|---|---|
| **order_number** | **PK** | Unique order number |
| order_date | | |
| status | | e.g. Pending, Shipped, Delivered |
| quantity_ordered | | Quantity of the product ordered |
| customer_id | FK | References Customer |
| product_code | FK | References Product |
| staff_id | FK | References Staff |

## Primary Key Summary

| Entity | Primary Key |
|---|---|
| Category | category_id |
| Product | product_code |
| Customer | customer_id |
| Staff | staff_id |
| Order | order_number |

## Relationships

| # | Entity A | Entity B | Cardinality | Explanation |
|---|---|---|---|---|
| 1 | categories | products | One-to-many | A category can contain many products, but a product belongs to exactly one category. |
| 2 | customers | orders | One-to-many | A customer can place many orders over time, but each order is placed by exactly one customer. |
| 3 | products | orders | One-to-many | A product can appear on many orders over time, but each order is for exactly one product. |
| 4 | staff | orders | One-to-many | A staff member can process many orders over time, but each order is processed by exactly one staff member. |

## Foreign keys that implement them

| Relationship | Foreign key | Located in the "many" table |
|---|---|---|
| categories to products | category_id | products |
| customers to orders | customer_id | orders |
| products to orders | product_code | orders |
| staff to orders | staff_id | orders |

## Notes

- There are no one-to-one relationships in this design.
- There are no direct many-to-many relationships. Customers and products are indirectly many-to-many (a customer can buy many products and a product can be bought by many customers), but the orders table resolves this, because each order links exactly one customer to exactly one product.
- Every foreign key sits on the "many" side, in the orders table or the products table.
