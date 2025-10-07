# API Request/Response Examples

This document contains practical examples for all major API endpoints with sample data that demonstrates real-world usage scenarios.

## Authentication Examples

### User Registration

**Request:**
```http
POST /v1/auth/register
Content-Type: application/json

{
  "email": "alice.johnson@example.com",
  "password": "SecurePass123!",
  "first_name": "Alice",
  "last_name": "Johnson",
  "phone": "+1-555-0199",
  "date_of_birth": "1992-08-15"
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiMTIzZTQ1NjctZTg5Yi0xMmQzLWE0NTYtNDI2NjE0MTc0MDAwIiwicm9sZSI6ImN1c3RvbWVyIiwiaWF0IjoxNjQwOTk1MjAwLCJleHAiOjE2NDA5OTg4MDB9.abc123def456",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiMTIzZTQ1NjctZTg5Yi0xMmQzLWE0NTYtNDI2NjE0MTc0MDAwIiwidHlwZSI6InJlZnJlc2giLCJpYXQiOjE2NDA5OTUyMDAsImV4cCI6MTY0MzU4NzIwMH0.xyz789uvw012",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "email": "alice.johnson@example.com",
    "first_name": "Alice",
    "last_name": "Johnson",
    "phone": "+1-555-0199",
    "date_of_birth": "1992-08-15",
    "role": "customer",
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

### User Login

**Request:**
```http
POST /v1/auth/login
Content-Type: application/json

{
  "email": "alice.johnson@example.com",
  "password": "SecurePass123!"
}
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "email": "alice.johnson@example.com",
    "first_name": "Alice",
    "last_name": "Johnson",
    "phone": "+1-555-0199",
    "role": "customer",
    "is_active": true
  }
}
```

## Product Management Examples

### Create Product Category

**Request:**
```http
POST /v1/categories
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "name": "Smartphones",
  "description": "Latest smartphones and mobile devices",
  "slug": "smartphones",
  "image_url": "https://cdn.example.com/categories/smartphones.jpg",
  "is_active": true
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "cat-123e4567-e89b-12d3-a456-426614174000",
  "name": "Smartphones",
  "description": "Latest smartphones and mobile devices",
  "parent_id": null,
  "slug": "smartphones",
  "image_url": "https://cdn.example.com/categories/smartphones.jpg",
  "is_active": true,
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

### Create Product

**Request:**
```http
POST /v1/products
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "name": "iPhone 15 Pro",
  "description": "The most advanced iPhone ever, featuring the powerful A17 Pro chip, stunning titanium design, and an incredible camera system that captures every detail.",
  "short_description": "Premium smartphone with A17 Pro chip and titanium design",
  "sku": "IPHONE15PRO",
  "price": 999.99,
  "compare_price": 1099.99,
  "cost_price": 750.00,
  "category_id": "cat-123e4567-e89b-12d3-a456-426614174000",
  "brand": "Apple",
  "weight": 0.187,
  "dimensions": {
    "length": 159.9,
    "width": 76.7,
    "height": 8.25
  },
  "is_active": true,
  "is_featured": true,
  "meta_title": "iPhone 15 Pro - Advanced Smartphone | TechStore",
  "meta_description": "Buy the latest iPhone 15 Pro with titanium design and A17 Pro chip. Free shipping, 1-year warranty."
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "name": "iPhone 15 Pro",
  "description": "The most advanced iPhone ever, featuring the powerful A17 Pro chip, stunning titanium design, and an incredible camera system that captures every detail.",
  "short_description": "Premium smartphone with A17 Pro chip and titanium design",
  "sku": "IPHONE15PRO",
  "price": 999.99,
  "compare_price": 1099.99,
  "cost_price": 750.00,
  "category_id": "cat-123e4567-e89b-12d3-a456-426614174000",
  "brand": "Apple",
  "weight": 0.187,
  "dimensions": {
    "length": 159.9,
    "width": 76.7,
    "height": 8.25
  },
  "is_active": true,
  "is_featured": true,
  "meta_title": "iPhone 15 Pro - Advanced Smartphone | TechStore",
  "meta_description": "Buy the latest iPhone 15 Pro with titanium design and A17 Pro chip. Free shipping, 1-year warranty.",
  "created_at": "2024-01-15T10:35:00Z",
  "updated_at": "2024-01-15T10:35:00Z"
}
```

### Create Product Variants

**Request:**
```http
POST /v1/products/prod-123e4567-e89b-12d3-a456-426614174000/variants
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "name": "iPhone 15 Pro - 128GB - Natural Titanium",
  "sku": "IPHONE15PRO128NT",
  "price": 999.99,
  "compare_price": 1099.99,
  "inventory_quantity": 50,
  "attributes": {
    "storage": "128GB",
    "color": "Natural Titanium",
    "color_hex": "#8E8E93"
  },
  "is_active": true
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "var-123e4567-e89b-12d3-a456-426614174001",
  "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "name": "iPhone 15 Pro - 128GB - Natural Titanium",
  "sku": "IPHONE15PRO128NT",
  "price": 999.99,
  "compare_price": 1099.99,
  "inventory_quantity": 50,
  "attributes": {
    "storage": "128GB",
    "color": "Natural Titanium",
    "color_hex": "#8E8E93"
  },
  "is_active": true,
  "created_at": "2024-01-15T10:40:00Z",
  "updated_at": "2024-01-15T10:40:00Z"
}
```

### Get Product with Variants

**Request:**
```http
GET /v1/products/prod-123e4567-e89b-12d3-a456-426614174000
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "name": "iPhone 15 Pro",
  "description": "The most advanced iPhone ever, featuring the powerful A17 Pro chip, stunning titanium design, and an incredible camera system that captures every detail.",
  "short_description": "Premium smartphone with A17 Pro chip and titanium design",
  "sku": "IPHONE15PRO",
  "price": 999.99,
  "compare_price": 1099.99,
  "brand": "Apple",
  "weight": 0.187,
  "dimensions": {
    "length": 159.9,
    "width": 76.7,
    "height": 8.25
  },
  "is_active": true,
  "is_featured": true,
  "variants": [
    {
      "id": "var-123e4567-e89b-12d3-a456-426614174001",
      "name": "iPhone 15 Pro - 128GB - Natural Titanium",
      "sku": "IPHONE15PRO128NT",
      "price": 999.99,
      "inventory_quantity": 50,
      "attributes": {
        "storage": "128GB",
        "color": "Natural Titanium",
        "color_hex": "#8E8E93"
      },
      "is_active": true
    },
    {
      "id": "var-123e4567-e89b-12d3-a456-426614174002",
      "name": "iPhone 15 Pro - 256GB - Blue Titanium",
      "sku": "IPHONE15PRO256BT",
      "price": 1099.99,
      "inventory_quantity": 25,
      "attributes": {
        "storage": "256GB",
        "color": "Blue Titanium",
        "color_hex": "#5E7CE2"
      },
      "is_active": true
    }
  ],
  "images": [
    {
      "id": "img-123e4567-e89b-12d3-a456-426614174000",
      "image_url": "https://cdn.example.com/products/iphone15pro/main.jpg",
      "alt_text": "iPhone 15 Pro front view",
      "position": 0,
      "is_primary": true
    },
    {
      "id": "img-123e4567-e89b-12d3-a456-426614174001",
      "image_url": "https://cdn.example.com/products/iphone15pro/back.jpg",
      "alt_text": "iPhone 15 Pro back view",
      "position": 1,
      "is_primary": false
    }
  ],
  "reviews_summary": {
    "average_rating": 4.7,
    "total_reviews": 89
  },
  "created_at": "2024-01-15T10:35:00Z",
  "updated_at": "2024-01-15T10:35:00Z"
}
```

### List Products with Filtering

**Request:**
```http
GET /v1/products?category_id=cat-123e4567-e89b-12d3-a456-426614174000&min_price=500&max_price=1500&brand=Apple&is_featured=true&sort=price&order=asc&page=1&limit=12
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "products": [
    {
      "id": "prod-123e4567-e89b-12d3-a456-426614174000",
      "name": "iPhone 15 Pro",
      "short_description": "Premium smartphone with A17 Pro chip and titanium design",
      "sku": "IPHONE15PRO",
      "price": 999.99,
      "compare_price": 1099.99,
      "brand": "Apple",
      "is_featured": true,
      "created_at": "2024-01-15T10:35:00Z"
    },
    {
      "id": "prod-123e4567-e89b-12d3-a456-426614174003",
      "name": "iPhone 15 Pro Max",
      "short_description": "Largest and most advanced iPhone with 6.7-inch display",
      "sku": "IPHONE15PROMAX",
      "price": 1199.99,
      "compare_price": 1299.99,
      "brand": "Apple",
      "is_featured": true,
      "created_at": "2024-01-15T10:45:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 12,
    "total": 2,
    "total_pages": 1
  }
}
```

## Shopping Cart Examples

### Add Item to Cart

**Request:**
```http
POST /v1/cart/items
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "variant_id": "var-123e4567-e89b-12d3-a456-426614174001",
  "quantity": 1
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "cart-item-123e4567-e89b-12d3-a456-426614174000",
  "cart_id": "cart-123e4567-e89b-12d3-a456-426614174000",
  "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "variant_id": "var-123e4567-e89b-12d3-a456-426614174001",
  "product_name": "iPhone 15 Pro",
  "variant_name": "128GB - Natural Titanium",
  "sku": "IPHONE15PRO128NT",
  "quantity": 1,
  "price": 999.99,
  "total": 999.99,
  "created_at": "2024-01-15T11:00:00Z",
  "updated_at": "2024-01-15T11:00:00Z"
}
```

### Get Cart Contents

**Request:**
```http
GET /v1/cart
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "cart-123e4567-e89b-12d3-a456-426614174000",
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "items": [
    {
      "id": "cart-item-123e4567-e89b-12d3-a456-426614174000",
      "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
      "variant_id": "var-123e4567-e89b-12d3-a456-426614174001",
      "product_name": "iPhone 15 Pro",
      "variant_name": "128GB - Natural Titanium",
      "sku": "IPHONE15PRO128NT",
      "quantity": 1,
      "price": 999.99,
      "total": 999.99
    },
    {
      "id": "cart-item-123e4567-e89b-12d3-a456-426614174001",
      "product_id": "prod-123e4567-e89b-12d3-a456-426614174004",
      "variant_id": null,
      "product_name": "MagSafe Charger",
      "variant_name": null,
      "sku": "MAGSAFE_CHARGER",
      "quantity": 1,
      "price": 39.99,
      "total": 39.99
    }
  ],
  "subtotal": 1039.98,
  "total_items": 2,
  "created_at": "2024-01-15T11:00:00Z",
  "updated_at": "2024-01-15T11:05:00Z"
}
```

### Update Cart Item Quantity

**Request:**
```http
PUT /v1/cart/items/cart-item-123e4567-e89b-12d3-a456-426614174000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "quantity": 2
}
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "cart-item-123e4567-e89b-12d3-a456-426614174000",
  "cart_id": "cart-123e4567-e89b-12d3-a456-426614174000",
  "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "variant_id": "var-123e4567-e89b-12d3-a456-426614174001",
  "product_name": "iPhone 15 Pro",
  "variant_name": "128GB - Natural Titanium",
  "sku": "IPHONE15PRO128NT",
  "quantity": 2,
  "price": 999.99,
  "total": 1999.98,
  "updated_at": "2024-01-15T11:10:00Z"
}
```

## Order Management Examples

### Create Order

**Request:**
```http
POST /v1/orders
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "shipping_address": {
    "street_address": "123 Oak Street, Apt 4B",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94102",
    "country": "USA"
  },
  "billing_address": {
    "street_address": "123 Oak Street, Apt 4B",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94102",
    "country": "USA"
  },
  "payment_method": "credit_card",
  "coupon_code": "WELCOME10",
  "notes": "Please deliver to front desk if no one is home"
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "order-123e4567-e89b-12d3-a456-426614174000",
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "order_number": "ORD-2024-001234",
  "status": "pending",
  "subtotal": 1039.98,
  "tax_amount": 83.20,
  "shipping_amount": 9.99,
  "discount_amount": 104.00,
  "total_amount": 1029.17,
  "currency": "USD",
  "payment_status": "pending",
  "shipping_address": {
    "street_address": "123 Oak Street, Apt 4B",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94102",
    "country": "USA"
  },
  "billing_address": {
    "street_address": "123 Oak Street, Apt 4B",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94102",
    "country": "USA"
  },
  "notes": "Please deliver to front desk if no one is home",
  "created_at": "2024-01-15T11:15:00Z",
  "updated_at": "2024-01-15T11:15:00Z"
}
```

### Get Order Details

**Request:**
```http
GET /v1/orders/order-123e4567-e89b-12d3-a456-426614174000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "order-123e4567-e89b-12d3-a456-426614174000",
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "order_number": "ORD-2024-001234",
  "status": "confirmed",
  "subtotal": 1039.98,
  "tax_amount": 83.20,
  "shipping_amount": 9.99,
  "discount_amount": 104.00,
  "total_amount": 1029.17,
  "currency": "USD",
  "payment_status": "paid",
  "shipping_address": {
    "street_address": "123 Oak Street, Apt 4B",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94102",
    "country": "USA"
  },
  "billing_address": {
    "street_address": "123 Oak Street, Apt 4B",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94102",
    "country": "USA"
  },
  "items": [
    {
      "id": "order-item-123e4567-e89b-12d3-a456-426614174000",
      "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
      "variant_id": "var-123e4567-e89b-12d3-a456-426614174001",
      "product_name": "iPhone 15 Pro",
      "variant_name": "128GB - Natural Titanium",
      "sku": "IPHONE15PRO128NT",
      "quantity": 2,
      "price": 999.99,
      "total": 1999.98
    },
    {
      "id": "order-item-123e4567-e89b-12d3-a456-426614174001",
      "product_id": "prod-123e4567-e89b-12d3-a456-426614174004",
      "variant_id": null,
      "product_name": "MagSafe Charger",
      "variant_name": null,
      "sku": "MAGSAFE_CHARGER",
      "quantity": 1,
      "price": 39.99,
      "total": 39.99
    }
  ],
  "notes": "Please deliver to front desk if no one is home",
  "created_at": "2024-01-15T11:15:00Z",
  "updated_at": "2024-01-15T11:20:00Z"
}
```

### Update Order Status (Admin)

**Request:**
```http
PUT /v1/orders/order-123e4567-e89b-12d3-a456-426614174000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9... (admin token)
Content-Type: application/json

{
  "status": "shipped",
  "notes": "Shipped via FedEx. Tracking: 1234567890"
}
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "order-123e4567-e89b-12d3-a456-426614174000",
  "order_number": "ORD-2024-001234",
  "status": "shipped",
  "payment_status": "paid",
  "total_amount": 1029.17,
  "notes": "Shipped via FedEx. Tracking: 1234567890",
  "updated_at": "2024-01-16T09:30:00Z"
}
```

## Review System Examples

### Create Product Review

**Request:**
```http
POST /v1/products/prod-123e4567-e89b-12d3-a456-426614174000/reviews
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "order_id": "order-123e4567-e89b-12d3-a456-426614174000",
  "rating": 5,
  "title": "Outstanding phone with incredible camera!",
  "comment": "I've been using this iPhone 15 Pro for two weeks now and I'm absolutely impressed. The camera quality is phenomenal, especially in low light conditions. The titanium build feels premium and durable. Battery life easily lasts a full day of heavy usage. The A17 Pro chip makes everything incredibly smooth and fast. Highly recommend!"
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "review-123e4567-e89b-12d3-a456-426614174000",
  "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "order_id": "order-123e4567-e89b-12d3-a456-426614174000",
  "rating": 5,
  "title": "Outstanding phone with incredible camera!",
  "comment": "I've been using this iPhone 15 Pro for two weeks now and I'm absolutely impressed. The camera quality is phenomenal, especially in low light conditions. The titanium build feels premium and durable. Battery life easily lasts a full day of heavy usage. The A17 Pro chip makes everything incredibly smooth and fast. Highly recommend!",
  "is_verified": true,
  "is_approved": false,
  "helpful_count": 0,
  "user_name": "Alice J.",
  "created_at": "2024-01-20T14:30:00Z",
  "updated_at": "2024-01-20T14:30:00Z"
}
```

### Get Product Reviews

**Request:**
```http
GET /v1/products/prod-123e4567-e89b-12d3-a456-426614174000/reviews?page=1&limit=5&verified_only=false
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "reviews": [
    {
      "id": "review-123e4567-e89b-12d3-a456-426614174000",
      "rating": 5,
      "title": "Outstanding phone with incredible camera!",
      "comment": "I've been using this iPhone 15 Pro for two weeks now and I'm absolutely impressed. The camera quality is phenomenal, especially in low light conditions...",
      "is_verified": true,
      "is_approved": true,
      "helpful_count": 12,
      "user_name": "Alice J.",
      "created_at": "2024-01-20T14:30:00Z"
    },
    {
      "id": "review-123e4567-e89b-12d3-a456-426614174001",
      "rating": 4,
      "title": "Great phone, but expensive",
      "comment": "Really solid upgrade from my iPhone 13. The new features are nice but the price point is quite high. Camera improvements are noticeable.",
      "is_verified": true,
      "is_approved": true,
      "helpful_count": 8,
      "user_name": "Mike T.",
      "created_at": "2024-01-18T10:15:00Z"
    },
    {
      "id": "review-123e4567-e89b-12d3-a456-426614174002",
      "rating": 5,
      "title": "Perfect for photography enthusiasts",
      "comment": "As a professional photographer, I'm impressed with the camera capabilities. The computational photography features are outstanding.",
      "is_verified": false,
      "is_approved": true,
      "helpful_count": 15,
      "user_name": "Sarah K.",
      "created_at": "2024-01-17T16:45:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 5,
    "total": 47,
    "total_pages": 10
  },
  "summary": {
    "average_rating": 4.7,
    "total_reviews": 47,
    "rating_distribution": {
      "5": 28,
      "4": 12,
      "3": 5,
      "2": 1,
      "1": 1
    }
  }
}
```

## Error Examples

### Validation Error

**Request:**
```http
POST /v1/auth/register
Content-Type: application/json

{
  "email": "invalid-email",
  "password": "123",
  "first_name": ""
}
```

**Response:**
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "Bad Request",
  "message": "Validation failed",
  "details": [
    {
      "field": "email",
      "message": "Email must be a valid email address"
    },
    {
      "field": "password",
      "message": "Password must be at least 8 characters long"
    },
    {
      "field": "first_name",
      "message": "First name is required"
    },
    {
      "field": "last_name",
      "message": "Last name is required"
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_abc123def456"
}
```

### Authentication Error

**Request:**
```http
GET /v1/users/me
Authorization: Bearer invalid_token
```

**Response:**
```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "error": "Unauthorized",
  "message": "Invalid or expired access token",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_xyz789uvw012"
}
```

### Resource Not Found

**Request:**
```http
GET /v1/products/nonexistent-product-id
```

**Response:**
```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": "Not Found",
  "message": "Product not found",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_def456ghi789"
}
```

### Permission Denied

**Request:**
```http
DELETE /v1/products/prod-123e4567-e89b-12d3-a456-426614174000
Authorization: Bearer customer_token
```

**Response:**
```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "error": "Forbidden",
  "message": "Insufficient permissions to delete products. Admin access required.",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_ghi789jkl012"
}
```

### Rate Limit Exceeded

**Request:**
```http
GET /v1/products
```

**Response:**
```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1640998800

{
  "error": "Too Many Requests",
  "message": "Rate limit exceeded. Maximum 100 requests per hour for unauthenticated users.",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_jkl012mno345"
}
```

## Advanced Use Cases

### Bulk Operations

**Create Multiple Product Variants:**
```http
POST /v1/products/prod-123e4567-e89b-12d3-a456-426614174000/variants/bulk
Authorization: Bearer admin_token
Content-Type: application/json

{
  "variants": [
    {
      "name": "iPhone 15 Pro - 128GB - Natural Titanium",
      "sku": "IPHONE15PRO128NT",
      "price": 999.99,
      "inventory_quantity": 50,
      "attributes": {"storage": "128GB", "color": "Natural Titanium"}
    },
    {
      "name": "iPhone 15 Pro - 256GB - Natural Titanium",
      "sku": "IPHONE15PRO256NT",
      "price": 1099.99,
      "inventory_quantity": 30,
      "attributes": {"storage": "256GB", "color": "Natural Titanium"}
    },
    {
      "name": "iPhone 15 Pro - 512GB - Natural Titanium",
      "sku": "IPHONE15PRO512NT",
      "price": 1299.99,
      "inventory_quantity": 15,
      "attributes": {"storage": "512GB", "color": "Natural Titanium"}
    }
  ]
}
```

### Complex Product Search

**Multi-criteria Search:**
```http
GET /v1/products/search?q=smartphone&categories=smartphones,electronics&price_min=500&price_max=1500&brands=Apple,Samsung&features=wireless_charging,face_recognition&sort=popularity&in_stock=true&rating_min=4.0
```

This comprehensive set of examples demonstrates the full capabilities of the ecommerce API with realistic data that would be used in a production environment. Each example includes proper HTTP status codes, headers, and detailed request/response bodies that showcase the API's functionality.