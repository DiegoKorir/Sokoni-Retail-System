# SOKONI RETAIL SYSTEM
- Sokoni is small retail chain based in Nairobi that wants to move its operations online. This markdown represents the work that goes behind in preparing a database for the same.

## Part 1
### Identify the entities
- `product` 
- `category`
- `customers`
- `order`
- `staff`
### List the attributes
 
| Entity | Attributes|
|:---------------|:---------|
| `product` | product_code(PK), name, description, unit_price, quantity |
| `category` | category_ID(PK), description, name |
| `customers` | customer_ID(PK), name, email, phone_number |
| `order` | order_ID(PK), order_date, status, customer_ID, product_ID, quantity, staff_ID |
| `staff` | staff_ID(PK), name, role |

### Identify the Relationships

category:product
- Relationship : category contains products; one category can have many orders but each product belongs to only one category.
- Cardinality : One-to-Many (1:N)

customer:order
- Relationship : customer places orders; one customer can place many orders but each order is placed by exactly one customer.
- Cardinality : One-to-Many (1:N)

product:order
- Relationship : an order is for a product; one product can appear on many different orders but each order is exactly one product.
- Cardinality : One-to-Many (1:N)

staff:order
- Relationship : staff member processes orders; One staff member can process many orders but each order processed by exactly one staff member.
- Cardinality : One-to-Many (1:N)
