# Ecommerce API Developer Documentation

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Base URL & Versioning](#base-url--versioning)
4. [Common Patterns](#common-patterns)
5. [Error Handling](#error-handling)
6. [API Endpoints](#api-endpoints)
7. [Data Models](#data-models)
8. [Status Codes Reference](#status-codes-reference)

## Overview

The Ecommerce API is a RESTful web service that provides comprehensive functionality for building modern ecommerce applications. This API supports user management, product catalog operations, shopping cart functionality, order processing, and customer reviews.

### Key Features
- **JWT-based authentication** with refresh token support
- **Role-based access control** (Customer, Admin, Vendor)
- **Complete CRUD operations** for all resources
- **Advanced filtering and pagination** for list endpoints
- **Comprehensive error handling** with detailed error messages
- **Rate limiting** to ensure fair usage

### API Characteristics
- **Architecture**: REST
- **Data Format**: JSON
- **Authentication**: JWT Bearer Token
- **Rate Limits**: 1000 req/hour (authenticated), 100 req/hour (guest)
- **Pagination**: Offset-based with `page` and `limit` parameters

---

## Authentication

The API uses JWT (JSON Web Token) for authentication. All protected endpoints require a valid access token in the Authorization header.

### Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    
    Client->>API: POST /auth/register or /auth/login
    API->>Client: access_token + refresh_token
    Client->>API: API requests with Authorization: Bearer <access_token>
    API->>Client: Protected resource data
    
    Note over Client,API: When access token expires
    Client->>API: POST /auth/refresh with refresh_token
    API->>Client: New access_token
```

### Token Usage

Include the access token in the Authorization header for all authenticated requests:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Token Expiration
- **Access Token**: 1 hour (3600 seconds)
- **Refresh Token**: 30 days

---

## Base URL & Versioning

| Environment | Base URL |
|-------------|----------|
| Production | `https://api.ecommerce.com/v1` |
| Staging | `https://staging-api.ecommerce.com/v1` |
| Development | `http://localhost:3000/v1` |

All endpoints are prefixed with `/v1` for version 1 of the API.

---

## Common Patterns

### Pagination

List endpoints support pagination using query parameters:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number (1-based) |
| `limit` | integer | 20 | Items per page (max: 100) |

**Example Request:**
```http
GET /v1/products?page=2&limit=50
```

**Pagination Response Format:**
```json
{
  "data": [...],
  "meta": {
    "page": 2,
    "limit": 50,
    "total": 1250,
    "total_pages": 25
  }
}
```

### Filtering and Sorting

Many list endpoints support filtering and sorting:

| Pattern | Example | Description |
|---------|---------|-------------|
| Field filtering | `?category_id=uuid` | Filter by specific field value |
| Range filtering | `?min_price=100&max_price=500` | Filter by value range |
| Search | `?search=keyword` | Text search in relevant fields |
| Sorting | `?sort=price&order=desc` | Sort by field with direction |

### UUID Format

All resource IDs use UUID v4 format:
```
123e4567-e89b-12d3-a456-426614174000
```

---

## Error Handling

All API errors follow a consistent format with detailed information to help developers debug issues.

### Error Response Structure

```json
{
  "error": "Error Type",
  "message": "Human-readable error description",
  "details": [
    {
      "field": "field_name",
      "message": "Field-specific error message"
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_123456789"
}
```

### Error Fields Explanation

| Field | Type | Description |
|-------|------|-------------|
| `error` | string | High-level error category |
| `message` | string | Human-readable error description |
| `details` | array | Field-specific validation errors (optional) |
| `timestamp` | string | ISO 8601 timestamp of the error |
| `request_id` | string | Unique identifier for the request |

---

## API Endpoints

### Authentication Endpoints

#### Register User

Creates a new user account and returns authentication tokens.

```http
POST /v1/auth/register
```

**Summary:** Register a new user account  
**Authentication:** Not required  
**Rate Limit:** Standard guest rate limit applies

**Request Body:**
```json
{
  "email": "alice.johnson@example.com",
  "password": "SecurePass123!",
  "first_name": "Alice",
  "last_name": "Johnson",
  "phone": "+1-555-0199",
  "date_of_birth": "1992-08-15"
}
```

**Request Fields:**

| Field | Type | Required | Constraints | Description |
|-------|------|----------|-------------|-------------|
| `email` | string | Yes | Valid email format | User's email address |
| `password` | string | Yes | Min 8 chars, must contain uppercase, lowercase, number, special char | User's password |
| `first_name` | string | Yes | 2-50 characters | User's first name |
| `last_name` | string | Yes | 2-50 characters | User's last name |
| `phone` | string | No | Valid phone format | User's phone number |
| `date_of_birth` | string | No | YYYY-MM-DD format | User's date of birth |

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 201 | Created | User registered successfully |
| 400 | Bad Request | Invalid input data |
| 409 | Conflict | Email already exists |
| 429 | Too Many Requests | Rate limit exceeded |

**Success Response (201):**
```json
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
    "date_of_birth": "1992-08-15",
    "role": "customer",
    "is_active": true,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

**Error Response (400):**
```json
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
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_abc123def456"
}
```

#### Login User

Authenticates a user and returns access tokens.

```http
POST /v1/auth/login
```

**Summary:** Authenticate user credentials and return JWT tokens  
**Authentication:** Not required  
**Rate Limit:** Standard guest rate limit applies

**Request Body:**
```json
{
  "email": "alice.johnson@example.com",
  "password": "SecurePass123!"
}
```

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | User's registered email address |
| `password` | string | Yes | User's password |

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Login successful |
| 400 | Bad Request | Missing or invalid fields |
| 401 | Unauthorized | Invalid credentials |
| 429 | Too Many Requests | Rate limit exceeded |

**Success Response (200):**
```json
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
    "role": "customer",
    "is_active": true
  }
}
```

#### Refresh Token

Generates a new access token using a valid refresh token.

```http
POST /v1/auth/refresh
```

**Summary:** Get new access token using refresh token  
**Authentication:** Not required (uses refresh token)

**Request Body:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Token refreshed successfully |
| 401 | Unauthorized | Invalid or expired refresh token |

**Success Response (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

### User Management Endpoints

#### Get Current User Profile

Retrieves the authenticated user's profile information.

```http
GET /v1/users/me
```

**Summary:** Get authenticated user's profile  
**Authentication:** Required  
**Permissions:** Any authenticated user

**Request Parameters:** None

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Profile retrieved successfully |
| 401 | Unauthorized | Invalid or missing token |

**Success Response (200):**
```json
{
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
```

#### Update Current User Profile

Updates the authenticated user's profile information.

```http
PUT /v1/users/me
```

**Summary:** Update authenticated user's profile  
**Authentication:** Required  
**Permissions:** Any authenticated user

**Request Body:**
```json
{
  "first_name": "Alice",
  "last_name": "Johnson-Smith",
  "phone": "+1-555-0199",
  "date_of_birth": "1992-08-15"
}
```

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `first_name` | string | No | User's first name |
| `last_name` | string | No | User's last name |
| `phone` | string | No | User's phone number |
| `date_of_birth` | string | No | User's date of birth (YYYY-MM-DD) |

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Profile updated successfully |
| 400 | Bad Request | Invalid input data |
| 401 | Unauthorized | Invalid or missing token |

### Product Management Endpoints

#### List Products

Retrieves a paginated list of products with optional filtering and sorting.

```http
GET /v1/products
```

**Summary:** Get paginated list of products with filtering options  
**Authentication:** Not required  
**Rate Limit:** Standard rate limits apply

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `page` | integer | No | 1 | Page number for pagination |
| `limit` | integer | No | 20 | Items per page (max: 100) |
| `category_id` | string (UUID) | No | - | Filter by category ID |
| `search` | string | No | - | Search in product name and description |
| `min_price` | number | No | - | Minimum price filter |
| `max_price` | number | No | - | Maximum price filter |
| `brand` | string | No | - | Filter by brand name |
| `is_featured` | boolean | No | - | Filter featured products |
| `sort` | string | No | created_at | Sort field (name, price, created_at, updated_at) |
| `order` | string | No | desc | Sort order (asc, desc) |

**Example Request:**
```http
GET /v1/products?category_id=cat-123&min_price=100&max_price=500&brand=Apple&sort=price&order=asc&page=1&limit=12
```

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Products retrieved successfully |
| 400 | Bad Request | Invalid query parameters |

**Success Response (200):**
```json
{
  "products": [
    {
      "id": "prod-123e4567-e89b-12d3-a456-426614174000",
      "name": "iPhone 15 Pro",
      "description": "The most advanced iPhone ever...",
      "short_description": "Premium smartphone with A17 Pro chip",
      "sku": "IPHONE15PRO",
      "price": 999.99,
      "compare_price": 1099.99,
      "brand": "Apple",
      "category_id": "cat-123e4567-e89b-12d3-a456-426614174000",
      "is_active": true,
      "is_featured": true,
      "created_at": "2024-01-15T10:35:00Z",
      "updated_at": "2024-01-15T10:35:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 12,
    "total": 150,
    "total_pages": 13
  }
}
```

#### Get Product Details

Retrieves detailed information about a specific product including variants and images.

```http
GET /v1/products/{id}
```

**Summary:** Get detailed product information with variants and images  
**Authentication:** Not required

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Product ID |

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Product retrieved successfully |
| 404 | Not Found | Product not found |

**Success Response (200):**
```json
{
  "id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "name": "iPhone 15 Pro",
  "description": "The most advanced iPhone ever, featuring the powerful A17 Pro chip...",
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
  "category_id": "cat-123e4567-e89b-12d3-a456-426614174000",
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
    }
  ],
  "images": [
    {
      "id": "img-123e4567-e89b-12d3-a456-426614174000",
      "image_url": "https://cdn.example.com/products/iphone15pro/main.jpg",
      "alt_text": "iPhone 15 Pro front view",
      "position": 0,
      "is_primary": true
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

#### Create Product

Creates a new product in the catalog.

```http
POST /v1/products
```

**Summary:** Create a new product (Admin/Vendor only)  
**Authentication:** Required  
**Permissions:** Admin or Vendor role

**Request Body:**
```json
{
  "name": "iPhone 15 Pro",
  "description": "The most advanced iPhone ever, featuring the powerful A17 Pro chip...",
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
  "meta_description": "Buy the latest iPhone 15 Pro with titanium design and A17 Pro chip."
}
```

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Product name |
| `description` | string | No | Detailed product description |
| `short_description` | string | No | Brief product description |
| `sku` | string | Yes | Unique product SKU |
| `price` | number | Yes | Product price |
| `compare_price` | number | No | Compare at price |
| `cost_price` | number | No | Cost price (admin only) |
| `category_id` | string (UUID) | No | Product category ID |
| `brand` | string | No | Product brand |
| `weight` | number | No | Product weight in kg |
| `dimensions` | object | No | Product dimensions |
| `is_active` | boolean | No | Product active status (default: true) |
| `is_featured` | boolean | No | Featured product flag (default: false) |
| `meta_title` | string | No | SEO meta title |
| `meta_description` | string | No | SEO meta description |

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 201 | Created | Product created successfully |
| 400 | Bad Request | Invalid input data |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Insufficient permissions |
| 409 | Conflict | SKU already exists |

### Shopping Cart Endpoints

#### Get Shopping Cart

Retrieves the current user's shopping cart with all items.

```http
GET /v1/cart
```

**Summary:** Get user's shopping cart contents  
**Authentication:** Required  
**Permissions:** Any authenticated user

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Cart retrieved successfully |
| 401 | Unauthorized | Authentication required |

**Success Response (200):**
```json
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
      "total": 999.99,
      "created_at": "2024-01-15T11:00:00Z",
      "updated_at": "2024-01-15T11:00:00Z"
    }
  ],
  "subtotal": 999.99,
  "total_items": 1,
  "created_at": "2024-01-15T11:00:00Z",
  "updated_at": "2024-01-15T11:05:00Z"
}
```

#### Add Item to Cart

Adds a product or product variant to the shopping cart.

```http
POST /v1/cart/items
```

**Summary:** Add product to shopping cart  
**Authentication:** Required  
**Permissions:** Any authenticated user

**Request Body:**
```json
{
  "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "variant_id": "var-123e4567-e89b-12d3-a456-426614174001",
  "quantity": 1
}
```

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `product_id` | string (UUID) | Yes | Product ID to add |
| `variant_id` | string (UUID) | No | Product variant ID (if applicable) |
| `quantity` | integer | No | Quantity to add (default: 1, min: 1) |

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 201 | Created | Item added to cart successfully |
| 400 | Bad Request | Invalid input data or out of stock |
| 401 | Unauthorized | Authentication required |
| 404 | Not Found | Product or variant not found |

**Success Response (201):**
```json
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

### Order Management Endpoints

#### Create Order

Creates a new order from the user's cart items.

```http
POST /v1/orders
```

**Summary:** Create order from cart contents  
**Authentication:** Required  
**Permissions:** Any authenticated user

**Request Body:**
```json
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

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `shipping_address` | object | Yes | Shipping address details |
| `billing_address` | object | Yes | Billing address details |
| `payment_method` | string | Yes | Payment method identifier |
| `coupon_code` | string | No | Discount coupon code |
| `notes` | string | No | Special delivery instructions |

**Address Object Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `street_address` | string | Yes | Street address |
| `city` | string | Yes | City name |
| `state` | string | Yes | State/province |
| `postal_code` | string | Yes | Postal/ZIP code |
| `country` | string | Yes | Country name |

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 201 | Created | Order created successfully |
| 400 | Bad Request | Invalid input data or empty cart |
| 401 | Unauthorized | Authentication required |

**Success Response (201):**
```json
{
  "id": "order-123e4567-e89b-12d3-a456-426614174000",
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "order_number": "ORD-2024-001234",
  "status": "pending",
  "subtotal": 999.99,
  "tax_amount": 79.99,
  "shipping_amount": 9.99,
  "discount_amount": 100.00,
  "total_amount": 989.97,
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

#### Get Order Details

Retrieves detailed information about a specific order.

```http
GET /v1/orders/{id}
```

**Summary:** Get detailed order information with items  
**Authentication:** Required  
**Permissions:** Order owner or Admin

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Order ID |

**Response Codes:**

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Order retrieved successfully |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Not authorized to view this order |
| 404 | Not Found | Order not found |

**Success Response (200):**
```json
{
  "id": "order-123e4567-e89b-12d3-a456-426614174000",
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "order_number": "ORD-2024-001234",
  "status": "confirmed",
  "subtotal": 999.99,
  "tax_amount": 79.99,
  "shipping_amount": 9.99,
  "discount_amount": 100.00,
  "total_amount": 989.97,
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
      "quantity": 1,
      "price": 999.99,
      "total": 999.99,
      "created_at": "2024-01-15T11:15:00Z"
    }
  ],
  "notes": "Please deliver to front desk if no one is home",
  "created_at": "2024-01-15T11:15:00Z",
  "updated_at": "2024-01-15T11:20:00Z"
}
```

---

## Data Models

### User Model

Represents a user account in the system.

```json
{
  "id": "string (UUID)",
  "email": "string (email format)",
  "first_name": "string",
  "last_name": "string",
  "phone": "string (optional)",
  "date_of_birth": "string (YYYY-MM-DD, optional)",
  "role": "string (customer|admin|vendor)",
  "is_active": "boolean",
  "created_at": "string (ISO 8601)",
  "updated_at": "string (ISO 8601)"
}
```

### Product Model

Represents a product in the catalog.

```json
{
  "id": "string (UUID)",
  "name": "string",
  "description": "string (optional)",
  "short_description": "string (optional)",
  "sku": "string (unique)",
  "price": "number (decimal)",
  "compare_price": "number (decimal, optional)",
  "cost_price": "number (decimal, optional)",
  "category_id": "string (UUID, optional)",
  "brand": "string (optional)",
  "weight": "number (decimal, optional)",
  "dimensions": "object (optional)",
  "is_active": "boolean",
  "is_featured": "boolean",
  "meta_title": "string (optional)",
  "meta_description": "string (optional)",
  "created_at": "string (ISO 8601)",
  "updated_at": "string (ISO 8601)"
}
```

### Order Model

Represents a customer order.

```json
{
  "id": "string (UUID)",
  "user_id": "string (UUID)",
  "order_number": "string (unique)",
  "status": "string (pending|confirmed|processing|shipped|delivered|cancelled|refunded)",
  "subtotal": "number (decimal)",
  "tax_amount": "number (decimal)",
  "shipping_amount": "number (decimal)",
  "discount_amount": "number (decimal)",
  "total_amount": "number (decimal)",
  "currency": "string (3-letter code)",
  "payment_status": "string (pending|paid|failed|refunded)",
  "shipping_address": "object",
  "billing_address": "object",
  "notes": "string (optional)",
  "created_at": "string (ISO 8601)",
  "updated_at": "string (ISO 8601)"
}
```

---

## Status Codes Reference

### Success Codes

| Code | Status | Usage | Description |
|------|--------|-------|-------------|
| 200 | OK | GET, PUT | Request successful, resource returned or updated |
| 201 | Created | POST | Resource created successfully |
| 204 | No Content | DELETE | Resource deleted successfully, no content returned |

### Client Error Codes

| Code | Status | Common Causes | Description |
|------|--------|---------------|-------------|
| 400 | Bad Request | Invalid JSON, missing required fields, validation errors | Request data is malformed or invalid |
| 401 | Unauthorized | Missing token, invalid token, expired token | Authentication required or failed |
| 403 | Forbidden | Insufficient permissions, role restrictions | Access denied due to permissions |
| 404 | Not Found | Invalid resource ID, deleted resource | Requested resource does not exist |
| 409 | Conflict | Duplicate email, duplicate SKU | Resource already exists |
| 422 | Unprocessable Entity | Business logic validation errors | Request valid but cannot be processed |
| 429 | Too Many Requests | Rate limit exceeded | Too many requests in time window |

### Server Error Codes

| Code | Status | Description |
|------|--------|-------------|
| 500 | Internal Server Error | Unexpected server error occurred |
| 502 | Bad Gateway | Upstream service unavailable |
| 503 | Service Unavailable | Service temporarily unavailable |

### Rate Limiting Headers

When rate limits are enforced, the following headers are included in responses:

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Maximum requests allowed per time window |
| `X-RateLimit-Remaining` | Remaining requests in current time window |
| `X-RateLimit-Reset` | Unix timestamp when the rate limit resets |

**Example:**
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

---

## Developer Notes

### Best Practices

1. **Always check HTTP status codes** before processing response data
2. **Handle rate limiting** by implementing exponential backoff
3. **Store and refresh JWT tokens** properly in your application
4. **Validate input data** on the client side before sending requests
5. **Use appropriate HTTP methods** for different operations
6. **Implement proper error handling** for all API calls

### Common Integration Patterns

#### Token Management
```javascript
// Example token refresh logic
async function makeAuthenticatedRequest(url, options = {}) {
  let response = await fetch(url, {
    ...options,
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json',
      ...options.headers
    }
  });

  if (response.status === 401) {
    // Token expired, refresh it
    await refreshAccessToken();
    response = await fetch(url, {
      ...options,
      headers: {
        'Authorization': `Bearer ${newAccessToken}`,
        'Content-Type': 'application/json',
        ...options.headers
      }
    });
  }

  return response;
}
```

#### Error Handling
```javascript
// Example error handling
try {
  const response = await fetch('/v1/products');
  
  if (!response.ok) {
    const errorData = await response.json();
    console.error('API Error:', errorData.message);
    
    // Handle specific error cases
    if (response.status === 400 && errorData.details) {
      errorData.details.forEach(detail => {
        console.error(`Field ${detail.field}: ${detail.message}`);
      });
    }
    
    return;
  }
  
  const data = await response.json();
  // Process successful response
} catch (error) {
  console.error('Network Error:', error);
}
```

### Testing Recommendations

1. **Use the provided Postman collection** for initial API exploration
2. **Test authentication flow** before implementing other features
3. **Verify error responses** to ensure proper error handling
4. **Test rate limiting** to understand service limits
5. **Validate all input edge cases** before production deployment

---

*This documentation is designed to provide developers with comprehensive information needed to integrate with the Ecommerce API effectively. For additional support or questions, please refer to the API support channels.*