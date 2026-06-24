# MongoDB Seed Database

Database name:

```js
ecommerce20db
```

This seed creates:

- **20 collections**
- **10 documents per collection**
- **200 documents total**

## Collections

1. users
2. roles
3. categories
4. brands
5. products
6. inventories
7. carts
8. cart_items
9. orders
10. order_items
11. payments
12. shipments
13. reviews
14. coupons
15. wishlists
16. addresses
17. suppliers
18. purchase_orders
19. notifications
20. settings

## How to Run

Save the JavaScript seed file as:

```bash
seed_mongodb_20_collections.js
```

Then run:

```bash
mongosh seed_mongodb_20_collections.js
```

## Check Database

```js
use ecommerce20db
show collections
db.products.find()
db.users.find()
```

## Full MongoDB Seed Script

```js
// MongoDB seed file
// Database: ecommerce20db
// 20 collections, 10 documents per collection
// Run: mongosh seed_mongodb_20_collections.js

const dbName = 'ecommerce20db';
const database = db.getSiblingDB(dbName);

print(`Using database: ${dbName}`);

// Clean old data first
database.users.drop();
database.roles.drop();
database.categories.drop();
database.brands.drop();
database.products.drop();
database.inventories.drop();
database.carts.drop();
database.cart_items.drop();
database.orders.drop();
database.order_items.drop();
database.payments.drop();
database.shipments.drop();
database.reviews.drop();
database.coupons.drop();
database.wishlists.drop();
database.addresses.drop();
database.suppliers.drop();
database.purchase_orders.drop();
database.notifications.drop();
database.settings.drop();

// Insert seed data
database.users.insertMany([
  {
    "_id": 1,
    "name": "User 1",
    "email": "user1@example.com",
    "phone": "+85510000001",
    "role_id": 2,
    "is_active": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 2,
    "name": "User 2",
    "email": "user2@example.com",
    "phone": "+85510000002",
    "role_id": 3,
    "is_active": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 3,
    "name": "User 3",
    "email": "user3@example.com",
    "phone": "+85510000003",
    "role_id": 1,
    "is_active": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 4,
    "name": "User 4",
    "email": "user4@example.com",
    "phone": "+85510000004",
    "role_id": 2,
    "is_active": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 5,
    "name": "User 5",
    "email": "user5@example.com",
    "phone": "+85510000005",
    "role_id": 3,
    "is_active": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 6,
    "name": "User 6",
    "email": "user6@example.com",
    "phone": "+85510000006",
    "role_id": 1,
    "is_active": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 7,
    "name": "User 7",
    "email": "user7@example.com",
    "phone": "+85510000007",
    "role_id": 2,
    "is_active": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 8,
    "name": "User 8",
    "email": "user8@example.com",
    "phone": "+85510000008",
    "role_id": 3,
    "is_active": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 9,
    "name": "User 9",
    "email": "user9@example.com",
    "phone": "+85510000009",
    "role_id": 1,
    "is_active": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 10,
    "name": "User 10",
    "email": "user10@example.com",
    "phone": "+855100000010",
    "role_id": 2,
    "is_active": false,
    "created_at": "2026-06-22T00:00:00Z"
  }
]);
print('Inserted 10 documents into users');

database.roles.insertMany([
  {
    "_id": 1,
    "name": "Admin",
    "permissions": [
      "create",
      "read",
      "update",
      "delete"
    ]
  },
  {
    "_id": 2,
    "name": "Manager",
    "permissions": [
      "create",
      "read",
      "update"
    ]
  },
  {
    "_id": 3,
    "name": "Customer",
    "permissions": [
      "read",
      "order"
    ]
  },
  {
    "_id": 4,
    "name": "Seller",
    "permissions": [
      "read",
      "sell"
    ]
  },
  {
    "_id": 5,
    "name": "Support",
    "permissions": [
      "read",
      "reply"
    ]
  },
  {
    "_id": 6,
    "name": "Editor",
    "permissions": [
      "read",
      "update"
    ]
  },
  {
    "_id": 7,
    "name": "Delivery",
    "permissions": [
      "read",
      "deliver"
    ]
  },
  {
    "_id": 8,
    "name": "Accountant",
    "permissions": [
      "read",
      "payment"
    ]
  },
  {
    "_id": 9,
    "name": "Guest",
    "permissions": [
      "read"
    ]
  },
  {
    "_id": 10,
    "name": "Super Admin",
    "permissions": [
      "all"
    ]
  }
]);
print('Inserted 10 documents into roles');

database.categories.insertMany([
  {
    "_id": 1,
    "name": "Electronics",
    "slug": "electronics",
    "is_active": true
  },
  {
    "_id": 2,
    "name": "Fashion",
    "slug": "fashion",
    "is_active": true
  },
  {
    "_id": 3,
    "name": "Food",
    "slug": "food",
    "is_active": true
  },
  {
    "_id": 4,
    "name": "Books",
    "slug": "books",
    "is_active": true
  },
  {
    "_id": 5,
    "name": "Furniture",
    "slug": "furniture",
    "is_active": true
  },
  {
    "_id": 6,
    "name": "Beauty",
    "slug": "beauty",
    "is_active": true
  },
  {
    "_id": 7,
    "name": "Sports",
    "slug": "sports",
    "is_active": true
  },
  {
    "_id": 8,
    "name": "Toys",
    "slug": "toys",
    "is_active": true
  },
  {
    "_id": 9,
    "name": "Automotive",
    "slug": "automotive",
    "is_active": true
  },
  {
    "_id": 10,
    "name": "Health",
    "slug": "health",
    "is_active": true
  }
]);
print('Inserted 10 documents into categories');

database.brands.insertMany([
  {
    "_id": 1,
    "name": "Apple",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 2,
    "name": "Samsung",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 3,
    "name": "Sony",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 4,
    "name": "Nike",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 5,
    "name": "Adidas",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 6,
    "name": "LG",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 7,
    "name": "Asus",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 8,
    "name": "Dell",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 9,
    "name": "Canon",
    "country": "Global",
    "is_active": true
  },
  {
    "_id": 10,
    "name": "Lenovo",
    "country": "Global",
    "is_active": true
  }
]);
print('Inserted 10 documents into brands');

database.products.insertMany([
  {
    "_id": 1,
    "name": "Product 1",
    "sku": "SKU-1001",
    "category_id": 1,
    "brand_id": 1,
    "price": 14.99,
    "discount": 5,
    "stock": 51,
    "is_active": true
  },
  {
    "_id": 2,
    "name": "Product 2",
    "sku": "SKU-1002",
    "category_id": 2,
    "brand_id": 2,
    "price": 19.99,
    "discount": 10,
    "stock": 52,
    "is_active": true
  },
  {
    "_id": 3,
    "name": "Product 3",
    "sku": "SKU-1003",
    "category_id": 3,
    "brand_id": 3,
    "price": 24.99,
    "discount": 0,
    "stock": 53,
    "is_active": true
  },
  {
    "_id": 4,
    "name": "Product 4",
    "sku": "SKU-1004",
    "category_id": 4,
    "brand_id": 4,
    "price": 29.99,
    "discount": 5,
    "stock": 54,
    "is_active": true
  },
  {
    "_id": 5,
    "name": "Product 5",
    "sku": "SKU-1005",
    "category_id": 5,
    "brand_id": 5,
    "price": 34.99,
    "discount": 10,
    "stock": 55,
    "is_active": true
  },
  {
    "_id": 6,
    "name": "Product 6",
    "sku": "SKU-1006",
    "category_id": 6,
    "brand_id": 6,
    "price": 39.99,
    "discount": 0,
    "stock": 56,
    "is_active": true
  },
  {
    "_id": 7,
    "name": "Product 7",
    "sku": "SKU-1007",
    "category_id": 7,
    "brand_id": 7,
    "price": 44.99,
    "discount": 5,
    "stock": 57,
    "is_active": true
  },
  {
    "_id": 8,
    "name": "Product 8",
    "sku": "SKU-1008",
    "category_id": 8,
    "brand_id": 8,
    "price": 49.99,
    "discount": 10,
    "stock": 58,
    "is_active": true
  },
  {
    "_id": 9,
    "name": "Product 9",
    "sku": "SKU-1009",
    "category_id": 9,
    "brand_id": 9,
    "price": 54.99,
    "discount": 0,
    "stock": 59,
    "is_active": true
  },
  {
    "_id": 10,
    "name": "Product 10",
    "sku": "SKU-1010",
    "category_id": 10,
    "brand_id": 10,
    "price": 59.99,
    "discount": 5,
    "stock": 60,
    "is_active": true
  }
]);
print('Inserted 10 documents into products');

database.inventories.insertMany([
  {
    "_id": 1,
    "product_id": 1,
    "warehouse": "Warehouse 1",
    "quantity": 103,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 2,
    "product_id": 2,
    "warehouse": "Warehouse 2",
    "quantity": 106,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 3,
    "product_id": 3,
    "warehouse": "Warehouse 3",
    "quantity": 109,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 4,
    "product_id": 4,
    "warehouse": "Warehouse 1",
    "quantity": 112,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 5,
    "product_id": 5,
    "warehouse": "Warehouse 2",
    "quantity": 115,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 6,
    "product_id": 6,
    "warehouse": "Warehouse 3",
    "quantity": 118,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 7,
    "product_id": 7,
    "warehouse": "Warehouse 1",
    "quantity": 121,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 8,
    "product_id": 8,
    "warehouse": "Warehouse 2",
    "quantity": 124,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 9,
    "product_id": 9,
    "warehouse": "Warehouse 3",
    "quantity": 127,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 10,
    "product_id": 10,
    "warehouse": "Warehouse 1",
    "quantity": 130,
    "min_stock": 10,
    "updated_at": "2026-06-22T00:00:00Z"
  }
]);
print('Inserted 10 documents into inventories');

database.carts.insertMany([
  {
    "_id": 1,
    "user_id": 1,
    "status": "active",
    "total_items": 2,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 2,
    "user_id": 2,
    "status": "checked_out",
    "total_items": 3,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 3,
    "user_id": 3,
    "status": "active",
    "total_items": 4,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 4,
    "user_id": 4,
    "status": "checked_out",
    "total_items": 1,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 5,
    "user_id": 5,
    "status": "active",
    "total_items": 2,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 6,
    "user_id": 6,
    "status": "checked_out",
    "total_items": 3,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 7,
    "user_id": 7,
    "status": "active",
    "total_items": 4,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 8,
    "user_id": 8,
    "status": "checked_out",
    "total_items": 1,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 9,
    "user_id": 9,
    "status": "active",
    "total_items": 2,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 10,
    "user_id": 10,
    "status": "checked_out",
    "total_items": 3,
    "created_at": "2026-06-22T00:00:00Z"
  }
]);
print('Inserted 10 documents into carts');

database.cart_items.insertMany([
  {
    "_id": 1,
    "cart_id": 1,
    "product_id": 1,
    "quantity": 2,
    "price": 14.99
  },
  {
    "_id": 2,
    "cart_id": 2,
    "product_id": 2,
    "quantity": 3,
    "price": 19.99
  },
  {
    "_id": 3,
    "cart_id": 3,
    "product_id": 3,
    "quantity": 1,
    "price": 24.99
  },
  {
    "_id": 4,
    "cart_id": 4,
    "product_id": 4,
    "quantity": 2,
    "price": 29.99
  },
  {
    "_id": 5,
    "cart_id": 5,
    "product_id": 5,
    "quantity": 3,
    "price": 34.99
  },
  {
    "_id": 6,
    "cart_id": 6,
    "product_id": 6,
    "quantity": 1,
    "price": 39.99
  },
  {
    "_id": 7,
    "cart_id": 7,
    "product_id": 7,
    "quantity": 2,
    "price": 44.99
  },
  {
    "_id": 8,
    "cart_id": 8,
    "product_id": 8,
    "quantity": 3,
    "price": 49.99
  },
  {
    "_id": 9,
    "cart_id": 9,
    "product_id": 9,
    "quantity": 1,
    "price": 54.99
  },
  {
    "_id": 10,
    "cart_id": 10,
    "product_id": 10,
    "quantity": 2,
    "price": 59.99
  }
]);
print('Inserted 10 documents into cart_items');

database.orders.insertMany([
  {
    "_id": 1,
    "order_no": "ORD-2026001",
    "user_id": 1,
    "status": "paid",
    "total": 35.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 2,
    "order_no": "ORD-2026002",
    "user_id": 2,
    "status": "shipped",
    "total": 45.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 3,
    "order_no": "ORD-2026003",
    "user_id": 3,
    "status": "completed",
    "total": 55.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 4,
    "order_no": "ORD-2026004",
    "user_id": 4,
    "status": "cancelled",
    "total": 65.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 5,
    "order_no": "ORD-2026005",
    "user_id": 5,
    "status": "pending",
    "total": 75.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 6,
    "order_no": "ORD-2026006",
    "user_id": 6,
    "status": "paid",
    "total": 85.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 7,
    "order_no": "ORD-2026007",
    "user_id": 7,
    "status": "shipped",
    "total": 95.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 8,
    "order_no": "ORD-2026008",
    "user_id": 8,
    "status": "completed",
    "total": 105.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 9,
    "order_no": "ORD-2026009",
    "user_id": 9,
    "status": "cancelled",
    "total": 115.5,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 10,
    "order_no": "ORD-2026010",
    "user_id": 10,
    "status": "pending",
    "total": 125.5,
    "created_at": "2026-06-22T00:00:00Z"
  }
]);
print('Inserted 10 documents into orders');

database.order_items.insertMany([
  {
    "_id": 1,
    "order_id": 1,
    "product_id": 1,
    "quantity": 2,
    "price": 14.99
  },
  {
    "_id": 2,
    "order_id": 2,
    "product_id": 2,
    "quantity": 3,
    "price": 19.99
  },
  {
    "_id": 3,
    "order_id": 3,
    "product_id": 3,
    "quantity": 4,
    "price": 24.99
  },
  {
    "_id": 4,
    "order_id": 4,
    "product_id": 4,
    "quantity": 1,
    "price": 29.99
  },
  {
    "_id": 5,
    "order_id": 5,
    "product_id": 5,
    "quantity": 2,
    "price": 34.99
  },
  {
    "_id": 6,
    "order_id": 6,
    "product_id": 6,
    "quantity": 3,
    "price": 39.99
  },
  {
    "_id": 7,
    "order_id": 7,
    "product_id": 7,
    "quantity": 4,
    "price": 44.99
  },
  {
    "_id": 8,
    "order_id": 8,
    "product_id": 8,
    "quantity": 1,
    "price": 49.99
  },
  {
    "_id": 9,
    "order_id": 9,
    "product_id": 9,
    "quantity": 2,
    "price": 54.99
  },
  {
    "_id": 10,
    "order_id": 10,
    "product_id": 10,
    "quantity": 3,
    "price": 59.99
  }
]);
print('Inserted 10 documents into order_items');

database.payments.insertMany([
  {
    "_id": 1,
    "order_id": 1,
    "method": "aba",
    "amount": 35.5,
    "status": "success",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 2,
    "order_id": 2,
    "method": "credit_card",
    "amount": 45.5,
    "status": "success",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 3,
    "order_id": 3,
    "method": "paypal",
    "amount": 55.5,
    "status": "failed",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 4,
    "order_id": 4,
    "method": "cash",
    "amount": 65.5,
    "status": "success",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 5,
    "order_id": 5,
    "method": "aba",
    "amount": 75.5,
    "status": "success",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 6,
    "order_id": 6,
    "method": "credit_card",
    "amount": 85.5,
    "status": "failed",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 7,
    "order_id": 7,
    "method": "paypal",
    "amount": 95.5,
    "status": "success",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 8,
    "order_id": 8,
    "method": "cash",
    "amount": 105.5,
    "status": "success",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 9,
    "order_id": 9,
    "method": "aba",
    "amount": 115.5,
    "status": "failed",
    "paid_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 10,
    "order_id": 10,
    "method": "credit_card",
    "amount": 125.5,
    "status": "success",
    "paid_at": "2026-06-22T00:00:00Z"
  }
]);
print('Inserted 10 documents into payments');

database.shipments.insertMany([
  {
    "_id": 1,
    "order_id": 1,
    "tracking_no": "TRK-9001",
    "carrier": "DHL",
    "status": "shipping",
    "address_id": 1
  },
  {
    "_id": 2,
    "order_id": 2,
    "tracking_no": "TRK-9002",
    "carrier": "FedEx",
    "status": "delivered",
    "address_id": 2
  },
  {
    "_id": 3,
    "order_id": 3,
    "tracking_no": "TRK-9003",
    "carrier": "Local Delivery",
    "status": "preparing",
    "address_id": 3
  },
  {
    "_id": 4,
    "order_id": 4,
    "tracking_no": "TRK-9004",
    "carrier": "J&T",
    "status": "shipping",
    "address_id": 4
  },
  {
    "_id": 5,
    "order_id": 5,
    "tracking_no": "TRK-9005",
    "carrier": "DHL",
    "status": "delivered",
    "address_id": 5
  },
  {
    "_id": 6,
    "order_id": 6,
    "tracking_no": "TRK-9006",
    "carrier": "FedEx",
    "status": "preparing",
    "address_id": 6
  },
  {
    "_id": 7,
    "order_id": 7,
    "tracking_no": "TRK-9007",
    "carrier": "Local Delivery",
    "status": "shipping",
    "address_id": 7
  },
  {
    "_id": 8,
    "order_id": 8,
    "tracking_no": "TRK-9008",
    "carrier": "J&T",
    "status": "delivered",
    "address_id": 8
  },
  {
    "_id": 9,
    "order_id": 9,
    "tracking_no": "TRK-9009",
    "carrier": "DHL",
    "status": "preparing",
    "address_id": 9
  },
  {
    "_id": 10,
    "order_id": 10,
    "tracking_no": "TRK-9010",
    "carrier": "FedEx",
    "status": "shipping",
    "address_id": 10
  }
]);
print('Inserted 10 documents into shipments');

database.reviews.insertMany([
  {
    "_id": 1,
    "user_id": 1,
    "product_id": 1,
    "rating": 2,
    "comment": "This is review comment 1",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 2,
    "user_id": 2,
    "product_id": 2,
    "rating": 3,
    "comment": "This is review comment 2",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 3,
    "user_id": 3,
    "product_id": 3,
    "rating": 4,
    "comment": "This is review comment 3",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 4,
    "user_id": 4,
    "product_id": 4,
    "rating": 5,
    "comment": "This is review comment 4",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 5,
    "user_id": 5,
    "product_id": 5,
    "rating": 1,
    "comment": "This is review comment 5",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 6,
    "user_id": 6,
    "product_id": 6,
    "rating": 2,
    "comment": "This is review comment 6",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 7,
    "user_id": 7,
    "product_id": 7,
    "rating": 3,
    "comment": "This is review comment 7",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 8,
    "user_id": 8,
    "product_id": 8,
    "rating": 4,
    "comment": "This is review comment 8",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 9,
    "user_id": 9,
    "product_id": 9,
    "rating": 5,
    "comment": "This is review comment 9",
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 10,
    "user_id": 10,
    "product_id": 10,
    "rating": 1,
    "comment": "This is review comment 10",
    "created_at": "2026-06-22T00:00:00Z"
  }
]);
print('Inserted 10 documents into reviews');

database.coupons.insertMany([
  {
    "_id": 1,
    "code": "SALE10",
    "type": "percentage",
    "value": 2,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 2,
    "code": "SALE20",
    "type": "fixed",
    "value": 4,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 3,
    "code": "SALE30",
    "type": "percentage",
    "value": 6,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 4,
    "code": "SALE40",
    "type": "fixed",
    "value": 8,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 5,
    "code": "SALE50",
    "type": "percentage",
    "value": 10,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 6,
    "code": "SALE60",
    "type": "fixed",
    "value": 12,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 7,
    "code": "SALE70",
    "type": "percentage",
    "value": 14,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 8,
    "code": "SALE80",
    "type": "fixed",
    "value": 16,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 9,
    "code": "SALE90",
    "type": "percentage",
    "value": 18,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  },
  {
    "_id": 10,
    "code": "SALE100",
    "type": "fixed",
    "value": 20,
    "is_active": true,
    "expires_at": "2026-12-31T23:59:59Z"
  }
]);
print('Inserted 10 documents into coupons');

database.wishlists.insertMany([
  {
    "_id": 1,
    "user_id": 1,
    "product_ids": [
      1,
      2
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 2,
    "user_id": 2,
    "product_ids": [
      2,
      3
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 3,
    "user_id": 3,
    "product_ids": [
      3,
      4
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 4,
    "user_id": 4,
    "product_ids": [
      4,
      5
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 5,
    "user_id": 5,
    "product_ids": [
      5,
      6
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 6,
    "user_id": 6,
    "product_ids": [
      6,
      7
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 7,
    "user_id": 7,
    "product_ids": [
      7,
      8
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 8,
    "user_id": 8,
    "product_ids": [
      8,
      9
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 9,
    "user_id": 9,
    "product_ids": [
      9,
      10
    ],
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 10,
    "user_id": 10,
    "product_ids": [
      10,
      1
    ],
    "created_at": "2026-06-22T00:00:00Z"
  }
]);
print('Inserted 10 documents into wishlists');

database.addresses.insertMany([
  {
    "_id": 1,
    "user_id": 1,
    "name": "Home Address 1",
    "city": "Phnom Penh",
    "district": "District 1",
    "street": "Street 101",
    "is_default": true
  },
  {
    "_id": 2,
    "user_id": 2,
    "name": "Home Address 2",
    "city": "Phnom Penh",
    "district": "District 2",
    "street": "Street 102",
    "is_default": false
  },
  {
    "_id": 3,
    "user_id": 3,
    "name": "Home Address 3",
    "city": "Phnom Penh",
    "district": "District 3",
    "street": "Street 103",
    "is_default": false
  },
  {
    "_id": 4,
    "user_id": 4,
    "name": "Home Address 4",
    "city": "Phnom Penh",
    "district": "District 4",
    "street": "Street 104",
    "is_default": false
  },
  {
    "_id": 5,
    "user_id": 5,
    "name": "Home Address 5",
    "city": "Phnom Penh",
    "district": "District 5",
    "street": "Street 105",
    "is_default": false
  },
  {
    "_id": 6,
    "user_id": 6,
    "name": "Home Address 6",
    "city": "Phnom Penh",
    "district": "District 6",
    "street": "Street 106",
    "is_default": false
  },
  {
    "_id": 7,
    "user_id": 7,
    "name": "Home Address 7",
    "city": "Phnom Penh",
    "district": "District 7",
    "street": "Street 107",
    "is_default": false
  },
  {
    "_id": 8,
    "user_id": 8,
    "name": "Home Address 8",
    "city": "Phnom Penh",
    "district": "District 8",
    "street": "Street 108",
    "is_default": false
  },
  {
    "_id": 9,
    "user_id": 9,
    "name": "Home Address 9",
    "city": "Phnom Penh",
    "district": "District 9",
    "street": "Street 109",
    "is_default": false
  },
  {
    "_id": 10,
    "user_id": 10,
    "name": "Home Address 10",
    "city": "Phnom Penh",
    "district": "District 10",
    "street": "Street 110",
    "is_default": false
  }
]);
print('Inserted 10 documents into addresses');

database.suppliers.insertMany([
  {
    "_id": 1,
    "name": "Supplier 1",
    "email": "supplier1@example.com",
    "phone": "+85512000001",
    "company": "Company 1",
    "is_active": true
  },
  {
    "_id": 2,
    "name": "Supplier 2",
    "email": "supplier2@example.com",
    "phone": "+85512000002",
    "company": "Company 2",
    "is_active": true
  },
  {
    "_id": 3,
    "name": "Supplier 3",
    "email": "supplier3@example.com",
    "phone": "+85512000003",
    "company": "Company 3",
    "is_active": true
  },
  {
    "_id": 4,
    "name": "Supplier 4",
    "email": "supplier4@example.com",
    "phone": "+85512000004",
    "company": "Company 4",
    "is_active": true
  },
  {
    "_id": 5,
    "name": "Supplier 5",
    "email": "supplier5@example.com",
    "phone": "+85512000005",
    "company": "Company 5",
    "is_active": true
  },
  {
    "_id": 6,
    "name": "Supplier 6",
    "email": "supplier6@example.com",
    "phone": "+85512000006",
    "company": "Company 6",
    "is_active": true
  },
  {
    "_id": 7,
    "name": "Supplier 7",
    "email": "supplier7@example.com",
    "phone": "+85512000007",
    "company": "Company 7",
    "is_active": true
  },
  {
    "_id": 8,
    "name": "Supplier 8",
    "email": "supplier8@example.com",
    "phone": "+85512000008",
    "company": "Company 8",
    "is_active": true
  },
  {
    "_id": 9,
    "name": "Supplier 9",
    "email": "supplier9@example.com",
    "phone": "+85512000009",
    "company": "Company 9",
    "is_active": true
  },
  {
    "_id": 10,
    "name": "Supplier 10",
    "email": "supplier10@example.com",
    "phone": "+855120000010",
    "company": "Company 10",
    "is_active": true
  }
]);
print('Inserted 10 documents into suppliers');

database.purchase_orders.insertMany([
  {
    "_id": 1,
    "supplier_id": 1,
    "product_id": 1,
    "quantity": 21,
    "cost": 8.5,
    "status": "ordered"
  },
  {
    "_id": 2,
    "supplier_id": 2,
    "product_id": 2,
    "quantity": 22,
    "cost": 11.5,
    "status": "received"
  },
  {
    "_id": 3,
    "supplier_id": 3,
    "product_id": 3,
    "quantity": 23,
    "cost": 14.5,
    "status": "draft"
  },
  {
    "_id": 4,
    "supplier_id": 4,
    "product_id": 4,
    "quantity": 24,
    "cost": 17.5,
    "status": "ordered"
  },
  {
    "_id": 5,
    "supplier_id": 5,
    "product_id": 5,
    "quantity": 25,
    "cost": 20.5,
    "status": "received"
  },
  {
    "_id": 6,
    "supplier_id": 6,
    "product_id": 6,
    "quantity": 26,
    "cost": 23.5,
    "status": "draft"
  },
  {
    "_id": 7,
    "supplier_id": 7,
    "product_id": 7,
    "quantity": 27,
    "cost": 26.5,
    "status": "ordered"
  },
  {
    "_id": 8,
    "supplier_id": 8,
    "product_id": 8,
    "quantity": 28,
    "cost": 29.5,
    "status": "received"
  },
  {
    "_id": 9,
    "supplier_id": 9,
    "product_id": 9,
    "quantity": 29,
    "cost": 32.5,
    "status": "draft"
  },
  {
    "_id": 10,
    "supplier_id": 10,
    "product_id": 10,
    "quantity": 30,
    "cost": 35.5,
    "status": "ordered"
  }
]);
print('Inserted 10 documents into purchase_orders');

database.notifications.insertMany([
  {
    "_id": 1,
    "user_id": 1,
    "title": "Notification 1",
    "message": "Your notification message 1",
    "is_read": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 2,
    "user_id": 2,
    "title": "Notification 2",
    "message": "Your notification message 2",
    "is_read": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 3,
    "user_id": 3,
    "title": "Notification 3",
    "message": "Your notification message 3",
    "is_read": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 4,
    "user_id": 4,
    "title": "Notification 4",
    "message": "Your notification message 4",
    "is_read": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 5,
    "user_id": 5,
    "title": "Notification 5",
    "message": "Your notification message 5",
    "is_read": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 6,
    "user_id": 6,
    "title": "Notification 6",
    "message": "Your notification message 6",
    "is_read": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 7,
    "user_id": 7,
    "title": "Notification 7",
    "message": "Your notification message 7",
    "is_read": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 8,
    "user_id": 8,
    "title": "Notification 8",
    "message": "Your notification message 8",
    "is_read": true,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 9,
    "user_id": 9,
    "title": "Notification 9",
    "message": "Your notification message 9",
    "is_read": false,
    "created_at": "2026-06-22T00:00:00Z"
  },
  {
    "_id": 10,
    "user_id": 10,
    "title": "Notification 10",
    "message": "Your notification message 10",
    "is_read": true,
    "created_at": "2026-06-22T00:00:00Z"
  }
]);
print('Inserted 10 documents into notifications');

database.settings.insertMany([
  {
    "_id": 1,
    "key": "setting_1",
    "value": "value_1",
    "group": "payment",
    "is_public": true
  },
  {
    "_id": 2,
    "key": "setting_2",
    "value": "value_2",
    "group": "mail",
    "is_public": false
  },
  {
    "_id": 3,
    "key": "setting_3",
    "value": "value_3",
    "group": "security",
    "is_public": true
  },
  {
    "_id": 4,
    "key": "setting_4",
    "value": "value_4",
    "group": "site",
    "is_public": false
  },
  {
    "_id": 5,
    "key": "setting_5",
    "value": "value_5",
    "group": "payment",
    "is_public": true
  },
  {
    "_id": 6,
    "key": "setting_6",
    "value": "value_6",
    "group": "mail",
    "is_public": false
  },
  {
    "_id": 7,
    "key": "setting_7",
    "value": "value_7",
    "group": "security",
    "is_public": true
  },
  {
    "_id": 8,
    "key": "setting_8",
    "value": "value_8",
    "group": "site",
    "is_public": false
  },
  {
    "_id": 9,
    "key": "setting_9",
    "value": "value_9",
    "group": "payment",
    "is_public": true
  },
  {
    "_id": 10,
    "key": "setting_10",
    "value": "value_10",
    "group": "mail",
    "is_public": false
  }
]);
print('Inserted 10 documents into settings');

// Optional indexes
database.users.createIndex({ email: 1 }, { unique: true });
database.products.createIndex({ sku: 1 }, { unique: true });
database.orders.createIndex({ order_no: 1 }, { unique: true });
database.coupons.createIndex({ code: 1 }, { unique: true });

print('✅ MongoDB seed completed successfully!');
print('Collections created: 20');
print('Documents inserted: 200');
```
