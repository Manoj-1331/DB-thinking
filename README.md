# ER Diagram Explanation for Instagram Thrift + Handmade Store

## Introduction

This database design is created for a small Instagram-based store that sells thrifted and handmade products. Initially, orders are managed through DMs and WhatsApp, but as the business grows, a structured database is needed to manage products, customers, orders, payments, and shipping.

---

## Customer Entity

We have a `Customer` entity with the following attributes:

- id (Primary Key)
- name
- phone
- email
- address
- createdAt
- updatedAt

The `id` is used as the primary key because each customer must be uniquely identifiable. Other attributes like name or phone number may not always be unique.

---

## Category Entity

The `Category` entity contains:

- id (Primary Key)
- name

Each product belongs to a category such as shirts, dresses, or accessories. The primary key ensures each category is uniquely identified.

---

## Product Entity

The `Product` entity includes:

- id (Primary Key)
- name
- description
- type (thrift or handmade)
- price
- categoryId (Foreign Key)
- createdAt
- updatedAt

The `categoryId` is a foreign key that links each product to a category. The `type` attribute distinguishes between thrift and handmade products.

---

## Product Variant Entity

The `ProductVariant` entity includes:

- id (Primary Key)
- productId (Foreign Key)
- size
- color
- condition
- sku

This entity is used to store variations of a product. A single product can have multiple variants based on size, color, or condition. Thrift items usually have only one variant, while handmade products can have multiple.

---

## Inventory Entity

The `Inventory` entity includes:

- id (Primary Key)
- product_variantId (Foreign Key)
- quantity

Inventory is managed at the variant level. This is important because different variants of the same product can have different stock levels. For thrift items, quantity is usually 1, while handmade items can have more.

---

## Order Entity

The `Order` entity includes:

- id (Primary Key)
- customerId (Foreign Key)
- orderDate
- totalAmount
- status

The `customerId` links each order to the customer who placed it. A customer can place multiple orders.

---

## Order Item Entity

The `OrderItem` entity includes:

- id (Primary Key)
- orderId (Foreign Key)
- product_variantId (Foreign Key)
- quantity
- price

This is a junction table used to resolve the many-to-many relationship between orders and product variants. One order can contain multiple products, and one product can appear in multiple orders.

---

## Payment Entity

The `Payment` entity includes:

- id (Primary Key)
- orderId (Foreign Key)
- amount
- payment_type
- status
- paymentDate

Each payment is linked to an order. This helps track whether an order has been paid, pending, or failed.

---

## Shipment Entity

The `Shipment` entity includes:

- id (Primary Key)
- orderId (Foreign Key)
- address
- status
- trackingNumber
- shippedDate
- deliveredDate

Shipment details are stored separately to track delivery status and logistics information.

---

## Relationships

### Customer to Order

One customer can place multiple orders, but each order belongs to one customer. This is a one-to-many relationship.

### Category to Product

One category can have multiple products, but each product belongs to one category. This is a one-to-many relationship.

### Product to Product Variant

One product can have multiple variants, but each variant belongs to one product. This is a one-to-many relationship.

### Product Variant to Inventory

Each variant has exactly one inventory record. This is a one-to-one relationship.

### Order to Order Item

One order can contain multiple items. This is a one-to-many relationship.

### Product Variant to Order Item

One variant can appear in multiple order items. This is a one-to-many relationship.

### Order to Product Variant

This is a many-to-many relationship because one order can contain multiple products and one product can appear in multiple orders. This is resolved using the OrderItem table.

### Order to Payment

Each order has one payment record. This is a one-to-one relationship.

### Order to Shipment

Each order has one shipment record. This is a one-to-one relationship.

---

## Conclusion

This design supports both thrift and handmade products by using a product variant system and inventory management. It maintains proper normalization, avoids redundancy, and clearly defines relationships between entities. It also supports order tracking, payment status, and shipping details in a structured and scalable way.
