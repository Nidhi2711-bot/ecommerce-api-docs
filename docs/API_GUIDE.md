# Ecommerce API Documentation

## Overview

This is a comprehensive REST API for a modern ecommerce platform built with scalability, security, and developer experience in mind. The API supports all essential ecommerce functionality including user management, product catalog, shopping cart, order processing, and customer reviews.

### Key Features

- **Complete CRUD Operations** for all resources
- **JWT-based Authentication** with refresh tokens
- **Role-based Access Control** (Customer, Admin, Vendor)
- **Advanced Product Management** with variants and inventory tracking
- **Shopping Cart** with session support for guest users
- **Order Management** with status tracking
- **Review System** with verification and moderation
- **Pagination** and **filtering** for all list endpoints
- **Comprehensive Error Handling** with detailed messages
- **Rate Limiting** to prevent abuse

### Technology Stack

- **API Standard**: OpenAPI 3.0.3
- **Authentication**: JWT Bearer Tokens
- **Database**: PostgreSQL with UUID primary keys
- **Pagination**: Offset-based with page/limit parameters
- **Rate Limiting**: 1000 req/hour (authenticated), 100 req/hour (guest)

## Quick Start

### Base URLs

| Environment | URL |
|-------------|-----|
| Production | `https://api.ecommerce.com/v1` |
| Staging | `https://staging-api.ecommerce.com/v1` |
| Development | `http://localhost:3000/v1` |

### Authentication

Most endpoints require authentication using JWT Bearer tokens:

```http
Authorization: Bearer <your-jwt-token>
```

#### Getting Started

1. **Register a new account**:
   ```bash
   curl -X POST https://api.ecommerce.com/v1/auth/register \
     -H "Content-Type: application/json" \
     -d '{
       "email": "john.doe@example.com",
       "password": "SecurePassword123!",
       "first_name": "John",
       "last_name": "Doe"
     }'
   ```

2. **Login to get tokens**:
   ```bash
   curl -X POST https://api.ecommerce.com/v1/auth/login \
     -H "Content-Type: application/json" \
     -d '{
       "email": "john.doe@example.com",
       "password": "SecurePassword123!"
     }'
   ```

3. **Use the access token** in subsequent requests:
   ```bash
   curl -X GET https://api.ecommerce.com/v1/users/me \
     -H "Authorization: Bearer <access-token>"
   ```

## API Endpoints

### Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/register` | Register a new user | No |
| POST | `/auth/login` | User login | No |
| POST | `/auth/refresh` | Refresh access token | No |

### User Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/users` | List users (admin only) | Yes |
| POST | `/users` | Create user (admin only) | Yes |
| GET | `/users/{id}` | Get user by ID | Yes |
| PUT | `/users/{id}` | Update user | Yes |
| DELETE | `/users/{id}` | Delete user (admin only) | Yes |
| GET | `/users/me` | Get current user profile | Yes |
| PUT | `/users/me` | Update current user profile | Yes |

### Product Categories

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/categories` | List categories | No |
| POST | `/categories` | Create category (admin only) | Yes |
| GET | `/categories/{id}` | Get category by ID | No |
| PUT | `/categories/{id}` | Update category (admin only) | Yes |
| DELETE | `/categories/{id}` | Delete category (admin only) | Yes |

### Products

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/products` | List products with filtering | No |
| POST | `/products` | Create product (admin/vendor only) | Yes |
| GET | `/products/{id}` | Get product details | No |
| PUT | `/products/{id}` | Update product (admin/vendor only) | Yes |
| DELETE | `/products/{id}` | Delete product (admin only) | Yes |

### Product Variants

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/products/{product_id}/variants` | List product variants | No |
| POST | `/products/{product_id}/variants` | Create variant (admin/vendor only) | Yes |
| GET | `/products/{product_id}/variants/{variant_id}` | Get variant details | No |
| PUT | `/products/{product_id}/variants/{variant_id}` | Update variant (admin/vendor only) | Yes |
| DELETE | `/products/{product_id}/variants/{variant_id}` | Delete variant (admin only) | Yes |

### Shopping Cart

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/cart` | Get current user's cart | Yes |
| POST | `/cart/items` | Add item to cart | Yes |
| PUT | `/cart/items/{item_id}` | Update cart item quantity | Yes |
| DELETE | `/cart/items/{item_id}` | Remove item from cart | Yes |
| DELETE | `/cart` | Clear entire cart | Yes |

### Orders

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/orders` | List user's orders | Yes |
| POST | `/orders` | Create new order | Yes |
| GET | `/orders/{id}` | Get order details | Yes |
| PUT | `/orders/{id}` | Update order status (admin only) | Yes |

### Reviews

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/products/{product_id}/reviews` | List product reviews | No |
| POST | `/products/{product_id}/reviews` | Create review | Yes |
| GET | `/reviews/{id}` | Get review details | No |
| PUT | `/reviews/{id}` | Update review (owner only) | Yes |
| DELETE | `/reviews/{id}` | Delete review (owner/admin only) | Yes |

## Common Patterns

### Pagination

All list endpoints support pagination using query parameters:

- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20, max: 100)

**Example:**
```
GET /products?page=2&limit=50
```

**Response includes pagination metadata:**
```json
{
  "products": [...],
  "meta": {
    "page": 2,
    "limit": 50,
    "total": 1250,
    "total_pages": 25
  }
}
```

### Filtering and Sorting

Many endpoints support filtering and sorting:

**Products filtering:**
```
GET /products?category_id=uuid&min_price=100&max_price=500&brand=Apple&sort=price&order=asc
```

**Orders filtering:**
```
GET /orders?status=shipped&page=1&limit=20
```

### Error Handling

All errors follow a consistent format:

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

**Common HTTP Status Codes:**

- `200` - Success
- `201` - Created
- `204` - No Content (successful deletion)
- `400` - Bad Request (validation error)
- `401` - Unauthorized (authentication required)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `409` - Conflict (resource already exists)
- `429` - Too Many Requests (rate limit exceeded)
- `500` - Internal Server Error

## Data Models

### User Roles

The API supports three user roles with different permissions:

| Role | Permissions |
|------|-------------|
| **customer** | - Manage own profile<br>- Browse products<br>- Manage cart and orders<br>- Write reviews |
| **vendor** | - All customer permissions<br>- Create and manage own products<br>- Manage product variants |
| **admin** | - All permissions<br>- Manage all users<br>- Manage categories<br>- Manage all products<br>- Moderate reviews |

### Product Structure

Products support complex hierarchical structures:

```
Product
├── Basic Info (name, description, price)
├── Category Assignment
├── SEO Data (meta_title, meta_description)
├── Product Variants
│   ├── Variant 1 (size: S, color: Red)
│   ├── Variant 2 (size: M, color: Blue)
│   └── ...
├── Images
│   ├── Primary Image
│   ├── Gallery Images
│   └── Variant-specific Images
└── Inventory Tracking
    ├── Stock Levels
    ├── Reserved Quantities
    └── Warehouse Locations
```

### Order Lifecycle

Orders progress through various states:

```
pending → confirmed → processing → shipped → delivered
                ↓
             cancelled
                ↓
             refunded
```

## Security

### Authentication Flow

1. **Registration/Login**: User provides credentials
2. **Token Generation**: Server returns access + refresh tokens
3. **API Access**: Client includes access token in Authorization header
4. **Token Refresh**: Use refresh token to get new access token when expired

### Rate Limiting

| User Type | Limit |
|-----------|-------|
| Authenticated | 1000 requests/hour |
| Guest | 100 requests/hour |

Rate limit headers are included in responses:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

### Data Protection

- Passwords are hashed using bcrypt
- Sensitive data is never returned in API responses
- User data access is restricted by role permissions
- All endpoints validate input data

## Best Practices

### API Integration

1. **Always handle errors gracefully**:
   ```javascript
   try {
     const response = await fetch('/api/products');
     if (!response.ok) {
       const error = await response.json();
       console.error('API Error:', error.message);
       return;
     }
     const data = await response.json();
   } catch (error) {
     console.error('Network Error:', error);
   }
   ```

2. **Implement token refresh logic**:
   ```javascript
   async function apiCall(url, options = {}) {
     let response = await fetch(url, {
       ...options,
       headers: {
         'Authorization': `Bearer ${accessToken}`,
         ...options.headers
       }
     });

     if (response.status === 401) {
       // Token expired, refresh it
       await refreshToken();
       response = await fetch(url, {
         ...options,
         headers: {
           'Authorization': `Bearer ${newAccessToken}`,
           ...options.headers
         }
       });
     }

     return response;
   }
   ```

3. **Use pagination for large datasets**:
   ```javascript
   async function getAllProducts() {
     let page = 1;
     let allProducts = [];
     
     while (true) {
       const response = await fetch(`/api/products?page=${page}&limit=100`);
       const data = await response.json();
       
       allProducts.push(...data.products);
       
       if (page >= data.meta.total_pages) break;
       page++;
     }
     
     return allProducts;
   }
   ```

### Performance Optimization

1. **Use appropriate page sizes** (20-50 items typically optimal)
2. **Filter at the API level** rather than client-side
3. **Cache frequently accessed data** (categories, featured products)
4. **Use ETags** for conditional requests when available

### Error Handling

1. **Check HTTP status codes** before parsing response
2. **Display user-friendly error messages**
3. **Log detailed errors** for debugging
4. **Implement retry logic** for network failures

## Common Use Cases

### Customer Registration and Login

```javascript
// Register new customer
const registerResponse = await fetch('/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'customer@example.com',
    password: 'SecurePassword123!',
    first_name: 'Jane',
    last_name: 'Smith'
  })
});

const { access_token, user } = await registerResponse.json();
```

### Product Browsing

```javascript
// Get featured products
const featuredProducts = await fetch('/api/products?is_featured=true&limit=12');

// Search products
const searchResults = await fetch('/api/products?search=smartphone&category_id=electronics-uuid');

// Get product details with variants
const productDetail = await fetch('/api/products/product-uuid');
```

### Shopping Cart Management

```javascript
// Add item to cart
await fetch('/api/cart/items', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    product_id: 'product-uuid',
    variant_id: 'variant-uuid',
    quantity: 2
  })
});

// Get cart contents
const cart = await fetch('/api/cart', {
  headers: { 'Authorization': `Bearer ${token}` }
});
```

### Order Processing

```javascript
// Create order from cart
const order = await fetch('/api/orders', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    shipping_address: {
      street_address: '123 Main St',
      city: 'New York',
      state: 'NY',
      postal_code: '10001',
      country: 'USA'
    },
    billing_address: { /* same structure */ },
    payment_method: 'credit_card',
    coupon_code: 'SAVE20'
  })
});
```

## Webhook Events

The API can send webhooks for important events:

| Event | Description |
|-------|-------------|
| `order.created` | New order placed |
| `order.paid` | Order payment confirmed |
| `order.shipped` | Order shipped |
| `order.delivered` | Order delivered |
| `user.registered` | New user registered |
| `product.created` | New product added |
| `review.created` | New review posted |

Webhook payloads include the full object data plus event metadata.

## SDKs and Tools

### JavaScript/TypeScript SDK

```bash
npm install @ecommerce/api-client
```

```javascript
import EcommerceAPI from '@ecommerce/api-client';

const api = new EcommerceAPI({
  baseURL: 'https://api.ecommerce.com/v1',
  accessToken: 'your-token'
});

const products = await api.products.list({ featured: true });
const order = await api.orders.create(orderData);
```

### Testing Tools

- **Postman Collection**: Import our complete API collection for testing
- **OpenAPI Generator**: Generate client SDKs in 40+ languages
- **Swagger UI**: Interactive API documentation and testing

## Support

### Documentation

- **OpenAPI Spec**: [Download YAML](../openapi/ecommerce-api.yaml)
- **Examples**: See [examples directory](../examples/) for code samples
- **Postman Collection**: [Download collection](../examples/ecommerce-api.postman_collection.json)

### Getting Help

- **API Support**: api-support@ecommerce.com
- **Developer Portal**: https://developers.ecommerce.com
- **Status Page**: https://status.ecommerce.com
- **GitHub Issues**: https://github.com/ecommerce/api-docs/issues

### Rate Limit Increases

Contact our support team for higher rate limits with:
- Use case description
- Expected request volume
- Business justification

---

*Last updated: October 7, 2024*
*API Version: 1.0.0*