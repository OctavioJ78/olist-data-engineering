# Schema Design - Olist E-commerce Dataset

## customers

| Column | Type | Constraints |
|---|---|---|
| `customer_id` | `VARCHAR(32)` | PRIMARY KEY |
| `customer_unique_id` | `VARCHAR(32)` | NOT NULL |
| `customer_zip_code_prefix` | `INTEGER` | NOT NULL |
| `customer_city` | `TEXT` | NOT NULL |
| `customer_state` | `VARCHAR(2)` | NOT NULL |

---

## orders

| Column | Type | Constraints |
|---|---|---|
| `order_id` | `VARCHAR(32)` | PRIMARY KEY |
| `customer_id` | `VARCHAR(32)` | NOT NULL, FOREIGN KEY |
| `order_status` | `TEXT` | NOT NULL |
| `order_purchase_timestamp` | `TIMESTAMP` | NOT NULL |
| `order_approved_at` | `TIMESTAMP` | NULL |
| `order_delivered_carrier_date` | `TIMESTAMP` | NULL |
| `order_delivered_customer_date` | `TIMESTAMP` | NULL |
| `order_estimated_delivery_date` | `TIMESTAMP` | NOT NULL |

### Foreign Key

```sql
CONSTRAINT fk_orders_customer
    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
```

---

## products

| Column | Type | Constraints |
|---|---|---|
| `product_id` | `VARCHAR(32)` | PRIMARY KEY |
| `product_category_name` | `TEXT` | NULL |
| `product_name_length` | `INTEGER` | NULL |
| `product_description_length` | `INTEGER` | NULL |
| `product_photos_qty` | `INTEGER` | NULL |
| `product_weight_g` | `INTEGER` | NULL |
| `product_length_cm` | `INTEGER` | NULL |
| `product_height_cm` | `INTEGER` | NULL |
| `product_width_cm` | `INTEGER` | NULL |

---

## sellers

| Column | Type | Constraints |
|---|---|---|
| `seller_id` | `VARCHAR(32)` | PRIMARY KEY |
| `seller_zip_code_prefix` | `INTEGER` | NOT NULL |
| `seller_city` | `TEXT` | NOT NULL |
| `seller_state` | `VARCHAR(2)` | NOT NULL |

---

## order_items

| Column | Type | Constraints |
|---|---|---|
| `order_id` | `VARCHAR(32)` | NOT NULL, FOREIGN KEY |
| `order_item_id` | `INTEGER` | NOT NULL |
| `product_id` | `VARCHAR(32)` | NOT NULL, FOREIGN KEY |
| `seller_id` | `VARCHAR(32)` | NOT NULL, FOREIGN KEY |
| `shipping_limit_date` | `TIMESTAMP` | NOT NULL |
| `price` | `DECIMAL(10,2)` | NOT NULL |
| `freight_value` | `DECIMAL(10,2)` | NOT NULL |

### Primary Key

```text
(order_id, order_item_id)
```

### Foreign Keys

```sql
CONSTRAINT fk_order_items_order
    FOREIGN KEY (order_id)
    REFERENCES orders(order_id)

CONSTRAINT fk_order_items_product
    FOREIGN KEY (product_id)
    REFERENCES products(product_id)

CONSTRAINT fk_order_items_seller
    FOREIGN KEY (seller_id)
    REFERENCES sellers(seller_id)
```

---

## order_payments

| Column | Type | Constraints |
|---|---|---|
| `order_id` | `VARCHAR(32)` | NOT NULL, FOREIGN KEY |
| `payment_sequential` | `INTEGER` | NOT NULL |
| `payment_type` | `TEXT` | NOT NULL |
| `payment_installments` | `INTEGER` | NOT NULL |
| `payment_value` | `DECIMAL(10,2)` | NOT NULL |

### Primary Key

```text
(order_id, payment_sequential)
```

### Foreign Key

```sql
CONSTRAINT fk_order_payments_order
    FOREIGN KEY (order_id)
    REFERENCES orders(order_id)
```

---

## order_reviews

| Column | Type | Constraints |
|---|---|---|
| `review_id` | `VARCHAR(32)` | PRIMARY KEY |
| `order_id` | `VARCHAR(32)` | NOT NULL, FOREIGN KEY |
| `review_score` | `INTEGER` | NOT NULL, CHECK 1-5 |
| `review_comment_title` | `TEXT` | NULL |
| `review_comment_message` | `TEXT` | NULL |
| `review_creation_date` | `TIMESTAMP` | NOT NULL |
| `review_answer_timestamp` | `TIMESTAMP` | NOT NULL |

### Foreign Key

```sql
CONSTRAINT fk_order_reviews_order
    FOREIGN KEY (order_id)
    REFERENCES orders(order_id)
```

### Check Constraint

```sql
CONSTRAINT chk_order_reviews_score
    CHECK (review_score BETWEEN 1 AND 5)
```

---

## product_category_name_translation

| Column | Type | Constraints |
|---|---|---|
| `product_category_name` | `TEXT` | PRIMARY KEY |
| `product_category_name_english` | `TEXT` | NOT NULL |

---

# Relationships

```text
customers
    │
    └──< orders
             │
             ├──< order_items >── products
             │         │
             │         └────────── sellers
             │
             ├──< order_payments
             │
             └──< order_reviews

products
    │
    └──< product_category_name_translation
```

---

# Constraints Summary

## Primary Keys

- `customers.customer_id`
- `orders.order_id`
- `products.product_id`
- `sellers.seller_id`
- `order_items(order_id, order_item_id)`
- `order_payments(order_id, payment_sequential)`
- `order_reviews.review_id`
- `product_category_name_translation.product_category_name`

## Foreign Keys

- `orders.customer_id` → `customers.customer_id`
- `order_items.order_id` → `orders.order_id`
- `order_items.product_id` → `products.product_id`
- `order_items.seller_id` → `sellers.seller_id`
- `order_payments.order_id` → `orders.order_id`
- `order_reviews.order_id` → `orders.order_id`

## Check Constraints

- `order_reviews.review_score` must be between 1 and 5.

---

# Notes

- Columns without `NOT NULL` explicitly allow `NULL`.
- `products` currently allows NULLs in all non-primary-key columns based on the current data analysis.
- `order_approved_at`, `order_delivered_carrier_date`, and `order_delivered_customer_date` allow NULL because these events may not have occurred for every order.
- `order_estimated_delivery_date` is currently defined as `NOT NULL`.
- `review_answer_timestamp` is currently defined as `NOT NULL`. This decision can be revised after validating the complete reviews dataset.
- Constraints can be modified later if data validation shows that the current assumptions do not match the actual dataset.