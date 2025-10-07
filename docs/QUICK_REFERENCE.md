# Ecommerce API Quick Reference

## Base Information

| Property | Value |
|----------|-------|
| **Base URL** | `https://api.ecommerce.com/v1` |
| **Authentication** | JWT Bearer Token |
| **Data Format** | JSON |
| **Rate Limits** | 1000/hour (auth), 100/hour (guest) |

## Authentication

```http
# Register
POST /v1/auth/register
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe"
}

# Login
POST /v1/auth/login
{ "email": "user@example.com", "password": "SecurePass123!" }

# Use token
Authorization: Bearer <access_token>
```

## Quick Status Codes

| Code | Meaning | When |
|------|---------|------|
| 200 | OK | Successful GET/PUT |
| 201 | Created | Successful POST |
| 400 | Bad Request | Validation error |
| 401 | Unauthorized | Auth required/failed |
| 403 | Forbidden | Permission denied |
| 404 | Not Found | Resource doesn't exist |
| 429 | Rate Limited | Too many requests |

## Core Endpoints Summary

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Create user account |
| POST | `/auth/login` | User login |
| POST | `/auth/refresh` | Refresh access token |

### Users
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/users/me` | ✓ | Get current user |
| PUT | `/users/me` | ✓ | Update profile |
| GET | `/users` | Admin | List users |

### Products
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/products` | - | List products |
| GET | `/products/{id}` | - | Get product details |
| POST | `/products` | Admin/Vendor | Create product |
| PUT | `/products/{id}` | Admin/Vendor | Update product |

### Shopping Cart
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/cart` | ✓ | Get cart contents |
| POST | `/cart/items` | ✓ | Add item to cart |
| PUT | `/cart/items/{id}` | ✓ | Update cart item |
| DELETE | `/cart/items/{id}` | ✓ | Remove cart item |

### Orders
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/orders` | ✓ | List user orders |
| POST | `/orders` | ✓ | Create order |
| GET | `/orders/{id}` | ✓ | Get order details |
| PUT | `/orders/{id}` | Admin | Update order status |

### Reviews
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/products/{id}/reviews` | - | List product reviews |
| POST | `/products/{id}/reviews` | ✓ | Create review |
| PUT | `/reviews/{id}` | Owner | Update review |

## Common Parameters

### Pagination
```
?page=1&limit=20
```

### Product Filtering
```
?category_id=uuid&search=keyword&min_price=100&max_price=500&brand=Apple&sort=price&order=asc
```

## Sample Requests & Responses

### Create Product
```http
POST /v1/products
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "iPhone 15 Pro",
  "sku": "IPHONE15PRO",
  "price": 999.99,
  "category_id": "cat-uuid",
  "brand": "Apple",
  "is_active": true
}
```

**Response (201):**
```json
{
  "id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "name": "iPhone 15 Pro",
  "sku": "IPHONE15PRO",
  "price": 999.99,
  "brand": "Apple",
  "is_active": true,
  "created_at": "2024-01-15T10:35:00Z"
}
```

### Add to Cart
```http
POST /v1/cart/items
Authorization: Bearer <token>
Content-Type: application/json

{
  "product_id": "prod-123e4567-e89b-12d3-a456-426614174000",
  "quantity": 1
}
```

**Response (201):**
```json
{
  "id": "cart-item-uuid",
  "product_name": "iPhone 15 Pro",
  "quantity": 1,
  "price": 999.99,
  "total": 999.99
}
```

### Create Order
```http
POST /v1/orders
Authorization: Bearer <token>
Content-Type: application/json

{
  "shipping_address": {
    "street_address": "123 Main St",
    "city": "New York",
    "state": "NY",
    "postal_code": "10001",
    "country": "USA"
  },
  "billing_address": { /* same structure */ },
  "payment_method": "credit_card"
}
```

**Response (201):**
```json
{
  "id": "order-uuid",
  "order_number": "ORD-2024-001234",
  "status": "pending",
  "total_amount": 1089.97,
  "payment_status": "pending"
}
```

## Error Response Format

```json
{
  "error": "Bad Request",
  "message": "Validation failed",
  "details": [
    {
      "field": "email",
      "message": "Email is required"
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_123456789"
}
```

## Data Types

| Field Type | Format | Example |
|------------|--------|---------|
| UUID | String | `123e4567-e89b-12d3-a456-426614174000` |
| Email | String | `user@example.com` |
| Date | ISO 8601 | `2024-01-15T10:30:00Z` |
| Price | Decimal | `999.99` |
| Phone | String | `+1-555-0123` |

## User Roles & Permissions

| Role | Permissions |
|------|-------------|
| **Customer** | - Own profile management<br>- Browse products<br>- Manage cart & orders<br>- Write reviews |
| **Vendor** | - All customer permissions<br>- Create/manage own products<br>- Manage product variants |
| **Admin** | - All permissions<br>- Manage all users<br>- Manage categories<br>- Moderate reviews |

## Product Structure

```
Product
├── Basic Info (name, price, SKU)
├── Category Assignment
├── Product Variants
│   ├── Size/Color Options
│   └── Individual Pricing
├── Images
├── Inventory Tracking
└── Reviews & Ratings
```

## Order Lifecycle

```
pending → confirmed → processing → shipped → delivered
                ↓
             cancelled → refunded
```

## Rate Limit Headers

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

## Common HTTP Headers

### Request Headers
```http
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json
```

### Response Headers
```http
Content-Type: application/json
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
```

## Development Tips

### Token Management
- Store access token securely
- Implement automatic refresh logic
- Handle 401 responses gracefully

### Error Handling
- Always check HTTP status codes
- Parse error details for field-specific messages
- Implement retry logic for 429 responses

### Performance
- Use pagination for large datasets
- Implement proper caching
- Filter server-side rather than client-side

## Testing URLs

| Environment | Base URL |
|-------------|----------|
| Production | `https://api.ecommerce.com/v1` |
| Staging | `https://staging-api.ecommerce.com/v1` |
| Development | `http://localhost:3000/v1` |

---

*Quick reference for developers. See full documentation for complete details.*