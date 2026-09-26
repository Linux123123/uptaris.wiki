# Architecture

## Application structure

Uptaris has a static React frontend, a Go/Gin JSON API, and a PostgreSQL database. The frontend calls `/api/v1`; GORM handles persistence. OpenAPI is generated from handler annotations and served through Swagger UI.

| Area | Responsibility |
| --- | --- |
| `frontend/src/routes` | Route parameters, search filters, page queries, and page composition |
| `frontend/src/components` | One custom component per file; shared forms, tables, filters, dialogs, and layouts |
| `frontend/src/components/ui` | Generated shadcn primitives; compound files remain intact |
| `frontend/src/lib` | API client, query definitions, authentication state, validation, and shared options |
| `backend/cmd` | Application entry points and dependency construction |
| `backend/routers` | Route registration and middleware wiring only |
| `backend/internal/handlers` | HTTP handlers calling application operations |
| `backend/internal/middleware` | Authentication checks, request limits, headers, and logging |
| `backend/internal/request` | Request types, JSON decoding, parameter and filter validation |
| `backend/internal/response` | Response types, HTTP error mapping, and pagination links |
| `backend/internal/inventory` | Server, monitor, and incident queries, validation, and transactions |
| `backend/internal/auth` | Passwords, JWTs, sessions, and user identity |
| `backend/internal/users` | User listing, role changes, and account deletion |
| `backend/internal/swagger` | Swagger UI static-file adapter |
| `backend/internal/models` | Database models |
| `backend/internal/database` | Database connection setup |
| `backend/internal/config` | Environment configuration |
| `backend/internal/observability` | Structured logging and Sentry event scrubbing |
| `backend/openapi` | Generated OpenAPI artifacts |
| `backend/migrations` | Versioned database schema |

TanStack Router owns navigation and URL search state. TanStack Query caches server data. TanStack Form manages inputs, and the authentication store holds the current user. Shared query invalidation refreshes resource lists and aggregate counts after mutations.

## Package boundaries

`cmd/api` constructs dependencies and passes them to the handler object. `routers` binds paths to handler methods. `handlers` uses `request`, `response`, `middleware`, and application operations. `inventory`, `auth`, and `users` import neither Gin nor HTTP packages: they accept `context.Context`, identity, and data, then return values and errors.

PATCH operations lock and reload the current row inside a transaction before applying and validating the submitted fields. Concurrent changes preserve unrelated fields. Deletion transactions live beside the corresponding resource operations. Request patch types alias inventory patch types so both layers share the same field definitions.

## Domain and ownership

A server belongs to a user and has many monitors. A monitor has many incidents. The required domain chain is **Server → Monitor → Incident**; users are outside that chain.

Nested API paths enforce parent-child membership. Viewers read their own resources, operators manage their own resources, and administrators manage all resources. Deleting a server or monitor soft-deletes descendants within a transaction. Deleting a user revokes sessions while retaining historical resource ownership for administrators.

## Manual monitoring scope

Operators record server and monitor status, then create or update incidents in the UI. Monitor type, target, interval, and expected health are configuration fields. The application does not send HTTP/TCP/ICMP probes or schedule automatic checks. Incident resolution happens when an operator marks an incident resolved; the API supplies a resolution timestamp if none was provided.

This is an explicit scope change from the original project proposal. Public status shows recorded aggregate counts, not independently measured availability.

## Authentication

Passwords use Argon2id hashes. An access JWT contains user ID, role, session ID, token ID, issuer, and expiration, signed with HS256. Access tokens stay in browser memory; the API checks the current session and stored role before accepting protected requests.

Refresh tokens are opaque random values delivered in an HttpOnly cookie. PostgreSQL stores their hashes. Refresh rotates the token atomically within its existing session. Logout, role changes, and account deletion revoke sessions, so previously issued access tokens are rejected. Default lifetimes are 15 minutes for access tokens and 30 days for refresh sessions.

After a reload, the frontend refreshes the session and fetches the current user. A protected request receiving 401 can refresh and retry once. Sign-out failure leaves the session visible so the user can retry revocation.

## Requests and feedback

Handlers reject malformed JSON, unknown fields, unsupported content types, oversized bodies, invalid values, and inaccessible resources with structured errors. Shared helpers validate filters and paginate domain lists. PostgreSQL failures produce a generic 503 without returning database details.

Frontend forms show validation messages and server errors. Successful writes show notifications and update cached data. Shared delete dialogs disable repeat submission and remain open when deletion fails. Status badges include text; color is supplementary.

## Deployment

The frontend target is Cloudflare Pages at `uptaris.linux123123.com`. The API target is the SparkedHost VPS at `uptaris-api.linux123123.com`, with nginx terminating HTTPS and forwarding to the Go process on loopback. PostgreSQL stores application data. Sentry is optional; JSON logs remain available without it.

Build, test, migration, and deployment commands stay in repository [development](https://github.com/Linux123123/uptaris/blob/main/docs/development.md), [testing](https://github.com/Linux123123/uptaris/blob/main/docs/testing.md), and [build](https://github.com/Linux123123/uptaris/blob/main/docs/build.md) guides.

---

[Home](Home) · [Project report](Project-Report) · [Lietuviškai](Architecture-lt-LT)
