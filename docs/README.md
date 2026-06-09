# E-Commerce Platform — Architecture & Configuration Reference

This document is the starting point for the DevOps graduation project. **Read this README — together with `docs/API.md` and `docs/METRICS.md` — before you begin any section.** Everything you build (Dockerfiles, Helm charts, Kubernetes manifests, monitoring, security policies) depends on understanding how these services fit together and what each one needs at startup.

---

## 1. The Big Picture

The application is a small but realistic e-commerce platform composed of five components:

| Component       | Type                       | Tech                | Listening port | What it does                                          |
|-----------------|----------------------------|---------------------|---------------:|-------------------------------------------------------|
| `frontend`      | Single-page application    | Angular + Nginx     |             80 | Serves the UI, proxies API calls to the backends      |
| `identity-api`  | Backend microservice       | .NET 10 (ASP.NET)   |           8080 | User registration, login, JWT issuance                |
| `catalog-api`   | Backend microservice       | .NET 10 (ASP.NET)   |           8080 | Product and category browsing, search                 |
| `order-api`     | Backend microservice       | .NET 10 (ASP.NET)   |           8080 | Order creation and order history                      |
| `mysql`         | Relational database        | MySQL 8             |           3306 | Single shared database for all three backends         |

The three backends do **not** talk to each other through a message bus, a service bus, or any async system. Communication is plain HTTP/JSON, REST-style, with JWT bearer tokens for authentication. There is exactly **one** internal service-to-service call in the whole system (`order-api` → `catalog-api`); everything else flows through the frontend.

```
          ┌──────────────────┐
          │     Browser      │
          └────────┬─────────┘
                   │  HTTPS
                   ▼
          ┌──────────────────┐
          │     frontend     │   Angular SPA + Nginx
          │   (Nginx :80)    │   Serves static assets, proxies /api/* to backends
          └─┬────────┬─────┬─┘
            │        │     │
   /api/identity  /api/catalog  /api/orders
            │        │     │
            ▼        ▼     ▼
     ┌──────────┐ ┌─────────┐ ┌─────────┐
     │ identity │ │ catalog │ │  order  │
     │   :8080  │ │  :8080  │ │  :8080  │
     └────┬─────┘ └────┬────┘ └────┬────┘
          │            │           │
          │            │   HTTP    │   order-api calls catalog-api
          │            │◄──────────┤   to validate product IDs / prices
          │            │           │   when an order is placed
          │            │           │
          ▼            ▼           ▼
        ┌────────────────────────────┐
        │         MySQL :3306        │
        │    (single shared DB:      │
        │      `ecommerce`)          │
        └────────────────────────────┘
```

---

## 2. How the Frontend Talks to the Backends

The frontend is a pure Angular SPA. After it is built (`ng build`), the static files are served by an **Nginx** container — that's why the frontend image listens on port 80, not on a Node.js port.

The browser never calls the backends directly. Instead, Nginx is configured as a **reverse proxy**: every URL beginning with `/api/identity/` is forwarded to `identity-api:8080`, every `/api/catalog/` to `catalog-api:8080`, and every `/api/orders/` to `order-api:8080`. The exact path map lives in the frontend's `nginx.conf`.

This pattern matters for two reasons:

- **No CORS headaches.** The browser only ever sees one origin (the frontend's hostname). All API traffic looks like same-origin requests because Nginx hides the backend hostnames.
- **The backend hostnames are internal.** In Docker Compose they resolve via the compose network (`identity-api`, `catalog-api`, `order-api`). In Kubernetes they resolve via Service DNS (`identity-api.<namespace>.svc.cluster.local`). The frontend image is identical in both environments — only Nginx's upstream hostnames change, and those are baked into `nginx.conf`.

### The login flow, end to end

1. The user submits the login form. The browser sends `POST /api/identity/login` to the frontend's Nginx.
2. Nginx forwards it to `identity-api:8080/login`.
3. `identity-api` checks the user's credentials against the `users` table in MySQL, and if valid, issues a **JWT** signed with `Jwt:Key`. The token contains the user's ID and role as claims, plus the `iss` (issuer) and `aud` (audience) values.
4. The browser stores the JWT and attaches it as `Authorization: Bearer <token>` on every subsequent request.
5. When `catalog-api` or `order-api` receives a request, it validates the JWT's signature using the **same** `Jwt:Key` and checks that `iss` and `aud` match its own configured values. This is why **all three backends must share the exact same `Jwt:Key`, `Jwt:Issuer`, and `Jwt:Audience`** — a token signed by `identity-api` has to be verifiable by the other two.

If those three values drift between services, every authenticated request after login fails with `401 Unauthorized` and the application appears broken in confusing ways. Be careful with this in your Helm values, ExternalSecrets, and CI environment variables.

---

## 3. How the Backends Talk to MySQL

All three backends share a single MySQL database called `ecommerce`. There is no per-service database — the trade-off (single shared schema vs. database-per-service) was made deliberately to keep the project focused on DevOps concerns rather than distributed-data concerns.

Each backend opens a connection pool to MySQL at startup using a connection string passed in via the `ConnectionStrings:MySQL` configuration value. The string follows MySQL's standard format:

```
Server=<host>;Port=3306;Database=ecommerce;User=<user>;Password=<password>;
```

Where each backend reads what:

- `identity-api` reads/writes the `users` table.
- `catalog-api` reads from the `categories` and `products` tables (and, in some endpoints, writes — for example, decrementing stock).
- `order-api` reads/writes the `orders` and `order_items` tables, and reads from `products` to snapshot product prices at the time of purchase.

There are foreign-key relationships across these tables — for example, `orders.user_id` references `users.id`, and `order_items.product_id` references `products.id`. This means **the schema must exist before any backend successfully serves traffic**. A backend that starts against an empty database will throw on its first query and crash-loop.

### The `01-schema.sql` File

The Graduation Project Archive includes a single SQL file at `mysql/init/01-schema.sql`. It contains the complete DDL for the `ecommerce` database: every `CREATE TABLE`, every index, every foreign key. It does **not** contain seed data — the application bootstraps an empty catalog and you exercise it by registering users and creating products through the API.

The script is idempotent. Every `CREATE TABLE` uses `IF NOT EXISTS` and every index/constraint is guarded similarly, so running the script repeatedly against a database that already has the schema is safe and a no-op. This idempotency is what allows the Section 4 init container to re-run the script on every rollout without breaking anything.

How the schema gets applied differs between environments, and this is something you handle as the DevOps engineer:

- **Section 1 (Docker Compose).** The MySQL container reads `/docker-entrypoint-initdb.d/` on first boot. You mount `01-schema.sql` into that directory; MySQL applies it once when the data volume is empty.
- **Section 4 onward (Kubernetes + RDS).** RDS is a managed instance — there is no filesystem you can mount into. You apply the schema via a Helm-rendered init container in `identity-api`'s pod that pipes `01-schema.sql` into RDS using the `mysql` CLI. Only `identity-api` runs this init container; the other two services start normally and assume the schema is already there.

Section 4 explains the init-container mechanics in detail.

---

## 4. The One Service-to-Service Call: `order-api` → `catalog-api`

When a user places an order, the browser sends `POST /api/orders` with a list of product IDs and quantities. Before `order-api` writes anything to the database, it needs to confirm two things about each product: that it exists, and what its current price is. Trusting the browser-supplied price would be a security disaster (the user would happily set every price to `0.01`).

To get this information, `order-api` makes a **server-side HTTP call** to `catalog-api`'s product-detail endpoint for each product in the order. It sends along the user's JWT in the `Authorization` header so `catalog-api` can authenticate the call exactly as it authenticates browser calls.

This is the only place in the system where one backend calls another. It is also why `order-api` — and only `order-api` — needs to know `catalog-api`'s URL at startup. The other two backends have no awareness of each other's existence.

In Docker Compose this URL is `http://catalog-api:8080`. In Kubernetes it is `http://catalog-api.<namespace>.svc.cluster.local:8080` (or, more commonly, just `http://catalog-api:8080` if `order-api` runs in the same namespace, since Kubernetes DNS resolves short names within a namespace).

This single call is also what motivates the Section 8 Istio AuthorizationPolicy table: `catalog-api` must allow calls from both `frontend` and `order-api`, while `identity-api` and `order-api` only need to allow `frontend`.

---

## 5. Environment Variables

Each backend is configured at startup via environment variables. The variables below are the **minimum set** each service needs — nothing about the application logic will work if any of them is missing or wrong.

All three backends use the **same** values for `Jwt:Key`, `Jwt:Issuer`, `Jwt:Audience`, and `ConnectionStrings:MySQL`. Only `order-api` additionally needs `CatalogApi:BaseUrl`.

> ASP.NET Core configuration variables are documented in the project specification itself; this section focuses on the application's own configuration.

### `identity-api`

| Variable                     | Required | Purpose                                                                       |
|------------------------------|:--------:|-------------------------------------------------------------------------------|
| `ConnectionStrings:MySQL`    |   yes    | MySQL connection string. Must point at the `ecommerce` database.              |
| `Jwt:Key`                    |   yes    | Signing key for JWTs. **Must be at least 32 characters.** Treat as a secret.  |
| `Jwt:Issuer`                 |   yes    | The `iss` claim written into every JWT this service issues.                   |
| `Jwt:Audience`               |   yes    | The `aud` claim written into every JWT this service issues.                   |

`identity-api` is the only service that **issues** JWTs. The other two only validate them.

### `catalog-api`

| Variable                     | Required | Purpose                                                                       |
|------------------------------|:--------:|-------------------------------------------------------------------------------|
| `ConnectionStrings:MySQL`    |   yes    | MySQL connection string. Must point at the same `ecommerce` database.         |
| `Jwt:Key`                    |   yes    | Used to **validate** incoming JWTs. Must match `identity-api`'s value exactly.|
| `Jwt:Issuer`                 |   yes    | Expected `iss` claim. Must match `identity-api`'s value exactly.              |
| `Jwt:Audience`               |   yes    | Expected `aud` claim. Must match `identity-api`'s value exactly.              |

### `order-api`

| Variable                     | Required | Purpose                                                                       |
|------------------------------|:--------:|-------------------------------------------------------------------------------|
| `ConnectionStrings:MySQL`    |   yes    | MySQL connection string. Must point at the same `ecommerce` database.         |
| `Jwt:Key`                    |   yes    | Used to validate incoming JWTs **and** to forward them to `catalog-api`.      |
| `Jwt:Issuer`                 |   yes    | Expected `iss` claim. Must match `identity-api`'s value exactly.              |
| `Jwt:Audience`               |   yes    | Expected `aud` claim. Must match `identity-api`'s value exactly.              |
| `CatalogApi:BaseUrl`         |   yes    | URL where `order-api` reaches `catalog-api` (e.g. `http://catalog-api:8080`). |

### What changes between environments

| Variable                     | Local Compose                                  | Kubernetes (staging / prod)                          |
|------------------------------|------------------------------------------------|------------------------------------------------------|
| `ConnectionStrings:MySQL`    | Plaintext in `docker-compose.yml`              | From AWS Secrets Manager via ExternalSecret          |
| `Jwt:Key`                    | Plaintext in `docker-compose.yml`              | From AWS Secrets Manager via ExternalSecret          |
| `Jwt:Issuer` / `Jwt:Audience`| Plaintext in `docker-compose.yml`              | Plaintext in ConfigMap (not secrets — they're public)|
| `CatalogApi:BaseUrl`         | `http://catalog-api:8080` (compose service DNS)| `http://catalog-api:8080` (Kubernetes service DNS)   |

Treat **any value containing a password, a connection string, or a JWT signing key as a secret** — it belongs in AWS Secrets Manager and is delivered to pods via ExternalSecret, never committed to git.

---

## 6. Where to Go Next

Before opening Section 1 of the project specification:

- Read **`docs/API.md`** — the full list of HTTP endpoints each backend exposes, including request/response shapes. As the DevOps engineer you will need this to fully understand how the backends work.
- Read **`docs/METRICS.md`** — the exact Prometheus metric names and labels each backend exports on `/metrics`. You will need this in Section 6 to write the ServiceMonitor and the Grafana dashboard panels.
- Skim **`mysql/init/01-schema.sql`** — you do not need to memorize it, but you should know which tables exist and which service owns which table. This makes Section 4's init-container approach feel obvious instead of mysterious.

Once you have read these three documents and this README, start with Section 1 of the project specification.
