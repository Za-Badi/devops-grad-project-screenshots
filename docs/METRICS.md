# Metrics Reference

Complete catalog of Prometheus metrics exposed by each microservice.

---

## Identity API (`identity-api:8080/metrics`)

### Custom Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `identity_registrations_total` | Counter | — | Total number of user registrations |
| `identity_logins_total` | Counter | `result` (`success`, `failure`) | Total number of login attempts |
| `identity_active_users` | Gauge | — | Total number of registered users |

### Example PromQL

```promql
# Registration rate (per minute)
rate(identity_registrations_total[5m]) * 60

# Login success rate
rate(identity_logins_total{result="success"}[5m]) / rate(identity_logins_total[5m])

# Failed login spike detection
rate(identity_logins_total{result="failure"}[5m]) > 0.5
```

### Suggested Alerts

- **HighFailedLogins:** `rate(identity_logins_total{result="failure"}[5m]) > 1` — possible brute-force attempt
- **NoRegistrations24h:** `increase(identity_registrations_total[24h]) == 0` — registration flow may be broken

---

## Catalog API (`catalog-api:8080/metrics`)

### Custom Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `catalog_products_total` | Gauge | — | Total number of products in catalog |
| `catalog_product_views_total` | Counter | `category` | Product detail views by category |
| `catalog_search_duration_seconds` | Histogram | `le` | Duration of search queries |

### Example PromQL

```promql
# Most viewed categories
topk(5, sum(rate(catalog_product_views_total[1h])) by (category))

# Search p95 latency
histogram_quantile(0.95, sum(rate(catalog_search_duration_seconds_bucket[5m])) by (le))

# Search p99 latency
histogram_quantile(0.99, sum(rate(catalog_search_duration_seconds_bucket[5m])) by (le))

# Search request rate
rate(catalog_search_duration_seconds_count[5m])
```

### Suggested Alerts

- **SlowCatalogSearch:** `histogram_quantile(0.95, sum(rate(catalog_search_duration_seconds_bucket[5m])) by (le)) > 0.5` — search latency exceeding 500ms
- **CatalogEmpty:** `catalog_products_total == 0` — no products available

---

## Order API (`order-api:8080/metrics`)

### Custom Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `order_created_total` | Counter | `status` | Total orders created by status |
| `order_value_total` | Counter | — | Running sum of all order amounts (USD) |
| `order_processing_duration_seconds` | Histogram | `le` | Time to process (validate + persist) an order |
| `order_items_per_order` | Histogram | `le` | Distribution of items per order |

### Example PromQL

```promql
# Orders per minute
rate(order_created_total[5m]) * 60

# Average order value (last hour)
rate(order_value_total[1h]) / rate(order_created_total[1h])

# Order processing p95
histogram_quantile(0.95, sum(rate(order_processing_duration_seconds_bucket[5m])) by (le))

# Average items per order
rate(order_items_per_order_sum[1h]) / rate(order_items_per_order_count[1h])
```

### Suggested Alerts

- **SlowOrderProcessing:** `histogram_quantile(0.95, sum(rate(order_processing_duration_seconds_bucket[5m])) by (le)) > 2` — order processing exceeding 2s
- **NoOrders1h:** `increase(order_created_total[1h]) == 0` — no orders in the last hour during business hours
- **HighOrderValue:** `rate(order_value_total[5m]) / rate(order_created_total[5m]) > 1000` — unusually large average order

---

## Auto-Provided Metrics (prometheus-net)

These are automatically exposed by `prometheus-net.AspNetCore` on all three services:

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `http_requests_received_total` | Counter | `code`, `method`, `controller`, `action` | Total HTTP requests |
| `http_request_duration_seconds` | Histogram | `code`, `method`, `controller`, `action` | HTTP request duration |
| `http_requests_in_progress` | Gauge | `method`, `controller` | Currently active requests |
| `dotnet_collection_count_total` | Counter | `generation` | GC collection count |
| `dotnet_total_memory_bytes` | Gauge | — | Total .NET memory |
| `process_cpu_seconds_total` | Counter | — | Total CPU time consumed |
| `process_open_handles` | Gauge | — | Open file descriptors |
| `process_working_set_bytes` | Gauge | — | Working set memory |

### Example PromQL

```promql
# Error rate across all services
sum(rate(http_requests_received_total{code=~"5.."}[5m])) / sum(rate(http_requests_received_total[5m]))

# HTTP p95 latency per service
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, job))

# Memory usage per service
process_working_set_bytes

# CPU usage per service
rate(process_cpu_seconds_total[5m])
```
