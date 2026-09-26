# API reference

All table paths begin with `/api/v1`. There are 26 application operations, including the 15 CRUD/list operations for servers, monitors, and incidents.

| Methods | Path | Purpose | Success codes |
| --- | --- | --- | --- |
| POST | `/auth/register` | Register a viewer | 201 |
| POST | `/auth/login` | Sign in and establish a session | 200 |
| POST | `/auth/refresh` | Rotate the refresh cookie and issue access token | 200 |
| POST | `/auth/logout` | Revoke the current session | 204 |
| GET | `/auth/me` | Read current user | 200 |
| GET | `/status` | Public recorded totals | 200 |
| GET | `/dashboard` | Totals within user scope | 200 |
| GET, POST | `/servers` | List or create servers | 200 / 201 |
| GET, PATCH, DELETE | `/servers/{serverId}` | Read, update, or delete server | 200 / 200 / 204 |
| GET, POST | `/servers/{serverId}/monitors` | List or create server monitors | 200 / 201 |
| GET, PATCH, DELETE | `/servers/{serverId}/monitors/{monitorId}` | Read, update, or delete monitor | 200 / 200 / 204 |
| GET, POST | `/servers/{serverId}/monitors/{monitorId}/incidents` | List or create monitor incidents | 200 / 201 |
| GET, PATCH, DELETE | `/servers/{serverId}/monitors/{monitorId}/incidents/{incidentId}` | Read, update, or delete incident | 200 / 200 / 204 |
| GET | `/incidents` | List incidents across accessible servers | 200 |
| GET | `/admin/users` | List users as administrator | 200 |
| PATCH, DELETE | `/admin/users/{userId}` | Change role or delete user | 200 / 204 |

## Scope, pagination, and errors

Viewers read their own resources, operators change their own resources, and administrators manage all resources. Child IDs must belong to the parent in the URL. Inaccessible or missing domain resources return 404.

Lists accept `page` and `pageSize` (1–100). Servers filter by `status`; monitors by `status` and `type`; incidents by `status` and `severity`. Responses contain `data`, `pagination`, and `links` (`self`, `next`, `previous`). Single-resource reads contain `data` and `_links`.

Input and access errors use 400, 401, 403, 404, 409, 413, 415, 422, and 429. Database outages return 503. Error shape: `{"error":{"code":"not_found","message":"server not found"}}`. Unexpected internal failures can return 500; success and error cases are checked manually through Swagger UI.

## Example and specification

Monitor creation body:

```json
{
  "name": "Public API",
  "type": "http",
  "target": "https://api.example.com/health",
  "intervalSeconds": 60,
  "expectedHealth": "200"
}
```

`POST /servers/{serverId}/monitors` returns 201, the created resource, and a `Location` header. A zero interval returns 422, malformed JSON returns 400, and a missing server returns 404. This stores manually managed configuration; it does not execute a network request.

[OpenAPI YAML](https://github.com/Linux123123/uptaris/blob/main/backend/openapi/swagger.yaml) supplies schemas and examples. Swagger UI is served at `/swagger/index.html` on the running API. `/healthz` returns 200 when the database is reachable, otherwise 503.

The [testing guide](https://github.com/Linux123123/uptaris/blob/main/docs/testing.md) walks through all 26 operations manually. Paste only the raw JWT into **Authorize**; Swagger UI adds the `Bearer ` prefix. The guide also documents the long-lived API testing token command.

---

[Home](Home) · [Architecture](Architecture) · [Lietuviškai](API-Reference-lt-LT)
