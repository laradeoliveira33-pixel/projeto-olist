# Modelo de Dados

## Relacionamentos

customers (1) -> (N) orders

orders (1) -> (N) order_items

orders (1) -> (N) payments

orders (1) -> (N) reviews

products (1) -> (N) order_items

sellers (1) -> (N) order_items

## Diagrama

```text
customers
    |
    | customer_id
    v
orders
    |
    | order_id
    v
order_items
   / \
  /   \
 v     v
products sellers

orders
  |
  ├── order_reviews
  |
  └── order_payments
```