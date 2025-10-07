# HTTP Status Codes Reference

## Overview

This document provides a comprehensive reference for all HTTP status codes used in the Ecommerce API, including when they occur, what they mean, and how to handle them.

## Status Code Categories

| Range | Category | Description |
|-------|----------|-------------|
| 2xx | Success | Request was successful |
| 4xx | Client Error | Error caused by client request |
| 5xx | Server Error | Error occurred on server side |

---

## Success Codes (2xx)

### 200 OK
**When:** GET, PUT requests succeed  
**Meaning:** Request successful, data returned or resource updated  
**Response Body:** Contains requested data or updated resource

**Example Scenarios:**
- GET `/products` - Products retrieved successfully
- GET `/users/me` - User profile retrieved
- PUT `/products/{id}` - Product updated successfully

**Sample Response:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "iPhone 15 Pro",
  "price": 999.99,
  "updated_at": "2024-01-15T10:30:00Z"
}
```

### 201 Created
**When:** POST requests create new resources successfully  
**Meaning:** New resource created successfully  
**Response Body:** Contains the newly created resource with generated fields

**Example Scenarios:**
- POST `/auth/register` - User account created
- POST `/products` - Product created
- POST `/cart/items` - Item added to cart
- POST `/orders` - Order created

**Sample Response:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "iPhone 15 Pro",
  "sku": "IPHONE15PRO",
  "price": 999.99,
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

### 204 No Content
**When:** DELETE requests succeed  
**Meaning:** Resource deleted successfully, no content to return  
**Response Body:** Empty

**Example Scenarios:**
- DELETE `/cart/items/{id}` - Cart item removed
- DELETE `/products/{id}` - Product deleted
- DELETE `/cart` - Cart cleared

**Headers:**
```http
HTTP/1.1 204 No Content
Content-Length: 0
```

---

## Client Error Codes (4xx)

### 400 Bad Request
**When:** Request data is invalid or malformed  
**Meaning:** Server cannot process request due to client error  
**Response Body:** Error details with validation information

**Common Causes:**
- Invalid JSON syntax
- Missing required fields
- Invalid field values
- Data type mismatches
- Business rule violations

**Example Scenarios:**
- POST `/auth/register` with invalid email format
- POST `/products` with negative price
- PUT `/cart/items/{id}` with invalid quantity

**Sample Response:**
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
      "field": "price",
      "message": "Price must be greater than 0"
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_abc123def456"
}
```

**How to Handle:**
1. Check `details` array for field-specific errors
2. Validate input data before retry
3. Display user-friendly error messages
4. Fix validation issues and resubmit

### 401 Unauthorized
**When:** Authentication is required or has failed  
**Meaning:** Request lacks valid authentication credentials  
**Response Body:** Error message about authentication

**Common Causes:**
- Missing Authorization header
- Invalid JWT token
- Expired access token
- Malformed token

**Example Scenarios:**
- GET `/users/me` without token
- POST `/cart/items` with expired token
- Any protected endpoint with invalid credentials

**Sample Response:**
```json
{
  "error": "Unauthorized",
  "message": "Invalid or expired access token",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_xyz789uvw012"
}
```

**How to Handle:**
1. Check if access token is present
2. Verify token hasn't expired
3. Attempt token refresh using refresh token
4. Redirect to login if refresh fails

**Token Refresh Flow:**
```javascript
if (response.status === 401) {
  const refreshResult = await refreshAccessToken();
  if (refreshResult.success) {
    // Retry original request with new token
    return retryWithNewToken(originalRequest);
  } else {
    // Redirect to login
    redirectToLogin();
  }
}
```

### 403 Forbidden
**When:** User lacks permission to access resource  
**Meaning:** Authentication succeeded but authorization failed  
**Response Body:** Error message about insufficient permissions

**Common Causes:**
- Role-based access restrictions
- Resource ownership restrictions
- Feature access limitations

**Example Scenarios:**
- Customer trying to DELETE `/products/{id}` (admin only)
- User trying to GET `/users` (admin only)
- Vendor trying to update another vendor's product

**Sample Response:**
```json
{
  "error": "Forbidden",
  "message": "Insufficient permissions to delete products. Admin access required.",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_ghi789jkl012"
}
```

**How to Handle:**
1. Check user role and permissions
2. Hide UI elements user cannot access
3. Display appropriate error message
4. Don't retry (permission won't change)

### 404 Not Found
**When:** Requested resource doesn't exist  
**Meaning:** Server cannot find the requested resource  
**Response Body:** Error message about missing resource

**Common Causes:**
- Invalid resource ID
- Resource was deleted
- Typo in endpoint URL
- User doesn't have access to resource

**Example Scenarios:**
- GET `/products/invalid-uuid`
- GET `/orders/{id}` for deleted order
- PUT `/users/nonexistent-id`

**Sample Response:**
```json
{
  "error": "Not Found",
  "message": "Product not found",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_def456ghi789"
}
```

**How to Handle:**
1. Verify resource ID is correct
2. Check if resource might have been deleted
3. Display "not found" message to user
4. Redirect to appropriate page (e.g., product list)

### 409 Conflict
**When:** Request conflicts with current resource state  
**Meaning:** Resource already exists or state conflict  
**Response Body:** Error message about the conflict

**Common Causes:**
- Duplicate email during registration
- Duplicate SKU when creating product
- Optimistic locking conflicts
- Business rule violations

**Example Scenarios:**
- POST `/auth/register` with existing email
- POST `/products` with existing SKU
- Updating resource that was modified by another user

**Sample Response:**
```json
{
  "error": "Conflict",
  "message": "A user with this email already exists",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_mno345pqr678"
}
```

**How to Handle:**
1. Check for duplicate values
2. Refresh resource state if needed
3. Inform user of conflict
4. Suggest alternative actions

### 422 Unprocessable Entity
**When:** Request is well-formed but semantically incorrect  
**Meaning:** Server understands request but cannot process it  
**Response Body:** Error details about business logic violations

**Common Causes:**
- Business rule violations
- Insufficient inventory
- Invalid state transitions
- Complex validation failures

**Example Scenarios:**
- Creating order with out-of-stock items
- Updating order status in invalid sequence
- Adding more items than available inventory

**Sample Response:**
```json
{
  "error": "Unprocessable Entity",
  "message": "Cannot create order with out-of-stock items",
  "details": [
    {
      "field": "items",
      "message": "iPhone 15 Pro (128GB) is out of stock"
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_stu901vwx234"
}
```

**How to Handle:**
1. Review business logic constraints
2. Update UI to reflect current state
3. Provide alternative options to user
4. Refresh data if needed

### 429 Too Many Requests
**When:** Rate limit exceeded  
**Meaning:** Too many requests sent in given time frame  
**Response Body:** Error message about rate limiting

**Common Causes:**
- Exceeding API rate limits
- Burst of requests from client
- Automated tools hitting API too frequently

**Rate Limits:**
- Authenticated users: 1000 requests/hour
- Guest users: 100 requests/hour

**Sample Response:**
```json
{
  "error": "Too Many Requests",
  "message": "Rate limit exceeded. Maximum 1000 requests per hour for authenticated users.",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_yza567bcd890"
}
```

**Response Headers:**
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1640998800
```

**How to Handle:**
1. Implement exponential backoff
2. Cache responses when possible
3. Reduce request frequency
4. Wait until rate limit resets

**Retry Logic:**
```javascript
async function makeRequestWithRetry(url, options, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    const response = await fetch(url, options);
    
    if (response.status !== 429) {
      return response;
    }
    
    const resetTime = response.headers.get('X-RateLimit-Reset');
    const waitTime = Math.min((resetTime - Date.now() / 1000) * 1000, 60000);
    
    await new Promise(resolve => setTimeout(resolve, waitTime));
  }
}
```

---

## Server Error Codes (5xx)

### 500 Internal Server Error
**When:** Unexpected server error occurs  
**Meaning:** Server encountered an error it cannot handle  
**Response Body:** Generic error message

**Common Causes:**
- Unhandled exceptions
- Database connectivity issues  
- Third-party service failures
- Configuration errors

**Sample Response:**
```json
{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred. Please try again later.",
  "timestamp": "2024-01-15T10:30:00Z",
  "request_id": "req_efg123hij456"
}
```

**How to Handle:**
1. Retry request after delay
2. Display generic error message
3. Log error details for debugging
4. Contact support if persistent

### 502 Bad Gateway
**When:** Server acting as gateway receives invalid response  
**Meaning:** Upstream server returned invalid response  
**Response Body:** Gateway error message

**Common Causes:**
- Database server down
- Payment service unavailable
- Load balancer issues
- Network connectivity problems

**How to Handle:**
1. Retry after short delay
2. Display service unavailable message
3. Check service status page
4. Implement circuit breaker pattern

### 503 Service Unavailable
**When:** Server temporarily unable to handle request  
**Meaning:** Service is temporarily overloaded or down  
**Response Body:** Service unavailable message

**Common Causes:**
- Planned maintenance
- Server overload
- Resource exhaustion
- Deployment in progress

**Response Headers:**
```http
Retry-After: 120
```

**How to Handle:**
1. Respect Retry-After header
2. Display maintenance message
3. Implement graceful degradation
4. Queue requests if possible

---

## Status Code Decision Tree

```
Request Received
├── Authentication Required?
│   ├── No Token → 401 Unauthorized
│   ├── Invalid Token → 401 Unauthorized
│   └── Valid Token → Continue
├── Permission Check
│   └── Insufficient Permissions → 403 Forbidden
├── Resource Exists?
│   └── No → 404 Not Found
├── Request Valid?
│   ├── Invalid JSON → 400 Bad Request
│   ├── Missing Fields → 400 Bad Request
│   ├── Validation Errors → 400 Bad Request
│   └── Business Logic Errors → 422 Unprocessable Entity
├── Rate Limited?
│   └── Yes → 429 Too Many Requests
├── Conflict?
│   └── Yes → 409 Conflict
├── Server Error?
│   └── Yes → 500/502/503
└── Success
    ├── Created → 201 Created
    ├── Updated/Retrieved → 200 OK
    └── Deleted → 204 No Content
```

---

## Testing Status Codes

### Using cURL

```bash
# Test 401 Unauthorized
curl -X GET https://api.ecommerce.com/v1/users/me

# Test 400 Bad Request
curl -X POST https://api.ecommerce.com/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "invalid-email"}'

# Test 404 Not Found
curl -X GET https://api.ecommerce.com/v1/products/invalid-uuid

# Test 429 Rate Limited (make many requests quickly)
for i in {1..150}; do
  curl -X GET https://api.ecommerce.com/v1/products
done
```

### Using JavaScript

```javascript
// Test different status codes
async function testStatusCodes() {
  const tests = [
    { url: '/users/me', expected: 401, description: 'No auth token' },
    { url: '/products/invalid-uuid', expected: 404, description: 'Invalid ID' },
    { url: '/auth/register', method: 'POST', body: {}, expected: 400, description: 'Invalid data' }
  ];

  for (const test of tests) {
    try {
      const response = await fetch(test.url, {
        method: test.method || 'GET',
        body: test.body ? JSON.stringify(test.body) : undefined,
        headers: test.body ? { 'Content-Type': 'application/json' } : {}
      });

      console.log(`${test.description}: ${response.status} (expected: ${test.expected})`);
      
      if (!response.ok) {
        const error = await response.json();
        console.log('Error details:', error);
      }
    } catch (error) {
      console.error('Request failed:', error);
    }
  }
}
```

---

## Best Practices for Handling Status Codes

### 1. Always Check Status Codes
```javascript
const response = await fetch('/api/products');
if (!response.ok) {
  // Handle error based on status code
  switch (response.status) {
    case 400:
      handleValidationError(await response.json());
      break;
    case 401:
      handleAuthError();
      break;
    case 404:
      handleNotFound();
      break;
    default:
      handleGenericError();
  }
  return;
}

const data = await response.json();
// Process successful response
```

### 2. Implement Retry Logic
```javascript
async function makeRequestWithRetry(url, options = {}, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, options);
      
      // Don't retry client errors (4xx)
      if (response.status >= 400 && response.status < 500 && response.status !== 429) {
        return response;
      }
      
      // Success or server error - return response
      if (response.ok || attempt === maxRetries) {
        return response;
      }
      
      // Wait before retry (exponential backoff)
      const delay = Math.pow(2, attempt) * 1000;
      await new Promise(resolve => setTimeout(resolve, delay));
      
    } catch (error) {
      if (attempt === maxRetries) throw error;
      
      // Wait before retry
      const delay = Math.pow(2, attempt) * 1000;
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
}
```

### 3. User-Friendly Error Messages
```javascript
function getErrorMessage(status, errorData) {
  switch (status) {
    case 400:
      return errorData.details 
        ? `Please fix the following: ${errorData.details.map(d => d.message).join(', ')}`
        : 'Please check your input and try again';
    case 401:
      return 'Please log in to continue';
    case 403:
      return 'You don\'t have permission to perform this action';
    case 404:
      return 'The requested item was not found';
    case 409:
      return errorData.message || 'This item already exists';
    case 429:
      return 'Too many requests. Please wait a moment and try again';
    case 500:
      return 'Something went wrong on our end. Please try again later';
    default:
      return 'An unexpected error occurred. Please try again';
  }
}
```

### 4. Logging and Monitoring
```javascript
function logApiError(response, errorData, context) {
  const logData = {
    status: response.status,
    url: response.url,
    error: errorData,
    timestamp: new Date().toISOString(),
    requestId: errorData.request_id,
    context
  };

  // Log to console in development
  if (process.env.NODE_ENV === 'development') {
    console.error('API Error:', logData);
  }

  // Send to monitoring service in production
  if (process.env.NODE_ENV === 'production') {
    sendToErrorTracking(logData);
  }
}
```

---

*This comprehensive status code reference helps developers understand, handle, and test all possible API responses effectively.*