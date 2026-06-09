# API Reference

All endpoints are accessible through the frontend Nginx proxy at `http://localhost:8080` or directly on each service's host port.

---

## Identity API

Base path: `/api/identity`

### POST `/api/identity/register`

Register a new user account.

**Request Body:**
```json
{
  "username": "alice",
  "email": "alice@example.com",
  "password": "password123"
}
```

**Response `201 Created`:**
```json
{
  "token": "eyJhbG...",
  "username": "alice",
  "userId": 1,
  "expiry": "2025-01-01T01:00:00Z"
}
```

**Errors:**
- `400` — Missing required fields
- `409` — Username or email already exists

---

### POST `/api/identity/login`

Authenticate and receive a JWT.

**Request Body:**
```json
{
  "username": "alice",
  "password": "password123"
}
```

**Response `200 OK`:**
```json
{
  "token": "eyJhbG...",
  "username": "alice",
  "userId": 1,
  "expiry": "2025-01-01T01:00:00Z"
}
```

**Errors:**
- `401` — Invalid credentials

---

## Catalog API

Base path: `/api/catalog`

### GET `/api/catalog/products`

List all products. Optionally filter by category.

**Query Parameters:**
- `categoryId` (optional) — filter by category ID

**Response `200 OK`:**
```json
[
  {
    "id": 1,
    "name": "Wireless Mouse",
    "description": "Ergonomic wireless mouse with USB receiver",
    "price": 29.99,
    "stock": 150,
    "categoryId": 1,
    "imageUrl": null,
    "category": { "id": 1, "name": "Electronics" }
  }
]
```

---

### GET `/api/catalog/products/{id}`

Get a single product by ID.

**Response `200 OK`:** Single product object (same shape as above)

**Errors:**
- `404` — Product not found

---

### GET `/api/catalog/products/search?q={query}`

Search products by name or description.

**Query Parameters:**
- `q` (required) — search term

**Response `200 OK`:** Array of matching products

**Errors:**
- `400` — Missing query parameter

---

### GET `/api/catalog/categories`

List all categories.

**Response `200 OK`:**
```json
[
  { "id": 1, "name": "Electronics" },
  { "id": 2, "name": "Books" },
  { "id": 3, "name": "Clothing" },
  { "id": 4, "name": "Home & Kitchen" }
]
```

---

### POST `/api/catalog/products` 🔒

Create a new product. Requires JWT.

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "name": "New Product",
  "description": "Description",
  "price": 19.99,
  "stock": 100,
  "categoryId": 1,
  "imageUrl": null
}
```

**Response `201 Created`:** The created product object

**Errors:**
- `400` — Invalid category
- `401` — Unauthorized

---

### PUT `/api/catalog/products/{id}` 🔒

Update a product. Requires JWT. All fields are optional.

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "name": "Updated Name",
  "price": 24.99
}
```

**Response `200 OK`:** The updated product

**Errors:**
- `400` — Invalid category
- `401` — Unauthorized
- `404` — Product not found

---

### DELETE `/api/catalog/products/{id}` 🔒

Delete a product. Requires JWT.

**Headers:** `Authorization: Bearer <token>`

**Response `204 No Content`**

**Errors:**
- `401` — Unauthorized
- `404` — Product not found

---

## Order API

Base path: `/api/orders`

All order endpoints require JWT authentication.

### POST `/api/orders` 🔒

Place a new order. The service calls catalog-api to validate products and prices.

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 4, "quantity": 1 }
  ]
}
```

**Response `201 Created`:**
```json
{
  "id": 1,
  "userId": 1,
  "status": "Pending",
  "total": 99.97,
  "createdAt": "2025-01-01T00:00:00Z",
  "items": [
    {
      "id": 1,
      "productId": 1,
      "productName": "Wireless Mouse",
      "unitPrice": 29.99,
      "quantity": 2
    },
    {
      "id": 2,
      "productId": 4,
      "productName": "Clean Code",
      "unitPrice": 39.99,
      "quantity": 1
    }
  ]
}
```

**Errors:**
- `400` — Empty items, product not found, or insufficient stock
- `401` — Unauthorized

---

### GET `/api/orders` 🔒

Get all orders for the authenticated user.

**Headers:** `Authorization: Bearer <token>`

**Response `200 OK`:** Array of order objects (newest first)

---

### GET `/api/orders/{id}` 🔒

Get a specific order (must belong to the authenticated user).

**Headers:** `Authorization: Bearer <token>`

**Response `200 OK`:** Single order object

**Errors:**
- `401` — Unauthorized
- `404` — Order not found or belongs to another user

---

### PATCH `/api/orders/{id}/cancel` 🔒

Cancel a pending order. Only orders with status `Pending` can be cancelled.

**Headers:** `Authorization: Bearer <token>`

**Response `200 OK`:**
```json
{
  "id": 1,
  "userId": 1,
  "status": "Cancelled",
  "total": 99.97,
  "createdAt": "2025-01-01T00:00:00Z",
  "items": [...]
}
```

**Errors:**
- `400` — Order is not in Pending status (already cancelled or completed)
- `401` — Unauthorized
- `404` — Order not found or belongs to another user

---

### DELETE `/api/orders/{id}` 🔒

Permanently remove a cancelled order. Only orders with status `Cancelled` can be deleted.

**Headers:** `Authorization: Bearer <token>`

**Response `204 No Content`**

**Errors:**
- `400` — Order is not in Cancelled status (only cancelled orders can be removed)
- `401` — Unauthorized
- `404` — Order not found or belongs to another user

---

## Common Endpoints (all services)

### GET `/health`

Health check endpoint. Returns healthy status including MySQL connectivity.

**Response `200 OK`:** `Healthy`

---

### GET `/metrics`

Prometheus metrics in text exposition format.
