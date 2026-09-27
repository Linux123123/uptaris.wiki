# API reference

The 45 application operations use the `/api/v1` prefix. The database health endpoint `/healthz` is outside that prefix.

[OpenAPI 3.1 — api-spec.yaml](https://github.com/Linux123123/uptaris/blob/main/api-spec.yaml)

Examples are illustrative. Replace `<access-jwt>`, cookies, OAuth codes and WebAuthn values with values from the corresponding sign-in flow. The browser creates the passkey cryptographic data.

## Access and lists

Viewers read their own records, operators manage their own records, and administrators manage all records. A monitor in a nested path must belong to the specified server; an incident must belong to the monitor. List parameters are `page` (starting at 1) and `pageSize` (1–100, default 20). Servers filter by `status`, monitors by `status` and `type`, and incidents by `status` and `severity`.

## Response codes

| Code | Meaning |
| --- | --- |
| 200 | OK; returned representation. |
| 201 | Resource created. |
| 204 | Success; no response body. |
| 302 | Redirect; destination in Location. |
| 400 | Invalid JSON, ID or query. |
| 401 | Authentication missing or invalid. |
| 403 | Role or origin not permitted. |
| 404 | Resource missing or inaccessible. |
| 409 | Conflict with account state. |
| 413 | Body exceeds 64 KiB. |
| 415 | Supplied body is not application/json. |
| 422 | Invalid fields or verification data. |
| 429 | Rate limit or authenticator lockout. |
| 500 | Unexpected internal failure. |
| 503 | Database or required configuration unavailable. |

Each operation lists its response codes below. Even read operations can return 413 or 415 when sent an invalid body. CORS can reject a request with an empty 403 response. Other error examples are included in `api-spec.yaml`.

```json
{"error":{"code":"not_found","message":"resource not found"}}
```

## 1. Get account sign-in settings

`GET /api/v1/account`

**Response codes:** 200, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/account HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"email":"operator@example.com","hasPassword":true,"providers":[{"id":"github","name":"GitHub","available":true,"connected":false},{"id":"google","name":"Google","available":true,"connected":true}],"twoFactorEnabled":false,"backupCodesRemaining":0}
```

## 2. List account passkeys

`GET /api/v1/account/passkeys`

**Response codes:** 200, 401, 403, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/account/passkeys HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"id":"1","name":"Work laptop","createdAt":"2026-09-27T10:00:00Z","lastUsedAt":null}]
```

## 3. Begin passkey enrollment

`POST /api/v1/account/passkeys/options`

**Response codes:** 200, 401, 403, 404, 413, 415, 429, 500, 503.

**Request**

```http
POST /api/v1/account/passkeys/options HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"ceremonyToken":"<ceremony-token>","optionsJSON":{"challenge":"<base64url-challenge>","rp":{"id":"localhost","name":"Uptaris"},"user":{"id":"<base64url-user-handle>","name":"operator@example.com","displayName":"operator@example.com"},"pubKeyCredParams":[{"type":"public-key","alg":-7},{"type":"public-key","alg":-257}],"timeout":300000,"attestation":"none","authenticatorSelection":{"residentKey":"required","requireResidentKey":true,"userVerification":"required"},"excludeCredentials":[]}}
```

## 4. Finish passkey enrollment

`POST /api/v1/account/passkeys/verify`

**Response codes:** 201, 400, 401, 403, 404, 413, 415, 422, 429, 500, 503.

Send the browser registration credential and the ceremony token from /account/passkeys/options.

**Request**

```http
POST /api/v1/account/passkeys/verify HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"ceremonyToken":"<ceremony-token>","name":"Work laptop","credential":{"id":"<credential-id>","rawId":"<credential-id>","type":"public-key","response":{"clientDataJSON":"<base64url-client-data>","attestationObject":"<base64url-attestation>","transports":["internal"]},"clientExtensionResults":{},"authenticatorAttachment":"platform"}}
```

**Response**

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"id":"1","name":"Work laptop","createdAt":"2026-09-27T10:00:00Z","lastUsedAt":null}
```

## 5. Remove account passkey

`DELETE /api/v1/account/passkeys/{id}`

**Response codes:** 204, 400, 401, 403, 404, 409, 413, 415, 429, 500, 503.

The last working sign-in method cannot be removed.

**Request**

```http
DELETE /api/v1/account/passkeys/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 204 No Content
```

## 6. Set or change account password

`PUT /api/v1/account/password`

**Response codes:** 204, 400, 401, 403, 404, 409, 413, 415, 422, 429, 500, 503.

Current password is required when one is already set. Other sessions are revoked.

**Request**

```http
PUT /api/v1/account/password HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"currentPassword":"UptarisDemo!2026","newPassword":"UpdatedDemo!2026"}
```

**Response**

```http
HTTP/1.1 204 No Content
```

## 7. Refresh backup codes

`POST /api/v1/account/two-factor/backup-codes`

**Response codes:** 200, 400, 401, 403, 404, 409, 413, 415, 422, 429, 500, 503.

Requires current password when present and a valid second factor. Old backup codes become invalid; other sessions are revoked.

**Request**

```http
POST /api/v1/account/two-factor/backup-codes HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"currentPassword":"UptarisDemo!2026","code":"123456","backupCode":false}
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"backupCodes":["00001-a1b2c-d3e4f-56789","00002-a1b2c-d3e4f-56789","00003-a1b2c-d3e4f-56789","00004-a1b2c-d3e4f-56789","00005-a1b2c-d3e4f-56789","00006-a1b2c-d3e4f-56789","00007-a1b2c-d3e4f-56789","00008-a1b2c-d3e4f-56789","00009-a1b2c-d3e4f-56789","0000a-a1b2c-d3e4f-56789"]}
```

## 8. Confirm authenticator enrollment

`POST /api/v1/account/two-factor/confirm`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 422, 429, 500, 503.

Use an authenticator code, not a backup code. Ten backup codes are returned once; other sessions are revoked.

**Request**

```http
POST /api/v1/account/two-factor/confirm HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"code":"123456","backupCode":false}
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"backupCodes":["00001-a1b2c-d3e4f-56789","00002-a1b2c-d3e4f-56789","00003-a1b2c-d3e4f-56789","00004-a1b2c-d3e4f-56789","00005-a1b2c-d3e4f-56789","00006-a1b2c-d3e4f-56789","00007-a1b2c-d3e4f-56789","00008-a1b2c-d3e4f-56789","00009-a1b2c-d3e4f-56789","0000a-a1b2c-d3e4f-56789"]}
```

## 9. Disable two-factor authentication

`POST /api/v1/account/two-factor/disable`

**Response codes:** 204, 400, 401, 403, 404, 409, 413, 415, 422, 429, 500, 503.

Requires current password when present and a valid second factor. Removes the authenticator and backup codes; other sessions are revoked.

**Request**

```http
POST /api/v1/account/two-factor/disable HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"currentPassword":"UptarisDemo!2026","code":"123456","backupCode":false}
```

**Response**

```http
HTTP/1.1 204 No Content
```

## 10. Start authenticator enrollment

`POST /api/v1/account/two-factor/setup`

**Response codes:** 200, 400, 401, 403, 404, 409, 413, 415, 422, 429, 500, 503.

Requires a configured encryption key. The enrollment expires after ten minutes.

**Request**

```http
POST /api/v1/account/two-factor/setup HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"currentPassword":"UptarisDemo!2026"}
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"secret":"JBSWY3DPEHPK3PXP","uri":"otpauth://totp/Uptaris:operator%40example.com?issuer=Uptaris&secret=JBSWY3DPEHPK3PXP","expiresAt":"2026-09-27T10:10:00Z"}
```

## 11. List users

`GET /api/v1/admin/users`

**Response codes:** 200, 400, 401, 403, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/admin/users?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"2","email":"operator@example.com","role":"operator","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/admin/users?page=1&pageSize=20","next":null,"previous":null}}
```

## 12. Delete user and revoke sessions

`DELETE /api/v1/admin/users/{userId}`

**Response codes:** 204, 400, 401, 403, 404, 409, 413, 415, 500, 503.

**Request**

```http
DELETE /api/v1/admin/users/2 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 204 No Content
```

## 13. Update user role

`PATCH /api/v1/admin/users/{userId}`

**Response codes:** 200, 400, 401, 403, 404, 409, 413, 415, 422, 500, 503.

**Request**

```http
PATCH /api/v1/admin/users/2 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"role":"operator"}
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"2","email":"operator@example.com","role":"operator","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 14. Log in

`POST /api/v1/auth/login`

**Response codes:** 200, 400, 401, 403, 413, 415, 422, 429, 500, 503.

With two-factor authentication enabled, 200 returns {"twoFactorRequired":true} and sets uptaris_two_factor instead of returning an access token.

**Request**

```http
POST /api/v1/auth/login HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"email":"operator@example.com","password":"UptarisDemo!2026"}
```

**Response**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_refresh=<refresh-token>; Path=/api/v1/auth; Max-Age=2592000; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"<access-jwt>","user":{"id":"2","email":"operator@example.com","role":"operator"}}
```

## 15. Log out

`POST /api/v1/auth/logout`

**Response codes:** 204, 401, 403, 413, 415, 500, 503.

**Request**

```http
POST /api/v1/auth/logout HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 204 No Content
Set-Cookie: uptaris_refresh=; Path=/api/v1/auth; Max-Age=0; HttpOnly; SameSite=Lax
```

## 16. Get authenticated user

`GET /api/v1/auth/me`

**Response codes:** 200, 401, 403, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/auth/me HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"2","email":"operator@example.com","role":"operator"}
```

## 17. Start OAuth sign-in

`GET /api/v1/auth/oauth/{provider}`

**Response codes:** 302, 403, 413, 415, 429, 500, 503.

**Request**

```http
GET /api/v1/auth/oauth/github HTTP/1.1
Host: localhost:8080
```

**Response**

```http
HTTP/1.1 302 Found
Location: https://github.com/login/oauth/authorize?client_id=example&state=example-state
Set-Cookie: uptaris_oauth_state=example-state|login; Path=/api/v1/auth/oauth; Max-Age=600; HttpOnly; SameSite=Lax
```

## 18. Complete OAuth sign-in or connection

`GET /api/v1/auth/oauth/{provider}/callback`

**Response codes:** 302, 403, 413, 415, 429, 500.

The provider and browser supply code, state and the matching state cookie. Success redirects to /oauth/callback, /two-factor or /app/settings; failure redirects with oauth_error.

**Request**

```http
GET /api/v1/auth/oauth/github/callback?code=example-code&state=example-state HTTP/1.1
Host: localhost:8080
Cookie: uptaris_oauth_state=example-state|login
```

**Response**

```http
HTTP/1.1 302 Found
Location: http://localhost:5173/oauth/callback
```

## 19. Disconnect OAuth provider

`DELETE /api/v1/auth/oauth/{provider}/link`

**Response codes:** 204, 401, 403, 404, 409, 413, 415, 500, 503.

The last working sign-in method cannot be removed.

**Request**

```http
DELETE /api/v1/auth/oauth/github/link HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 204 No Content
```

## 20. Start authenticated OAuth connection

`POST /api/v1/auth/oauth/{provider}/link`

**Response codes:** 200, 401, 403, 413, 415, 429, 500, 503.

**Request**

```http
POST /api/v1/auth/oauth/github/link HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_oauth_state=example-state|link; Path=/api/v1/auth/oauth; Max-Age=600; HttpOnly; SameSite=Lax
Content-Type: application/json

{"authorizeUrl":"https://github.com/login/oauth/authorize?client_id=example&state=example-state"}
```

## 21. Begin passkey sign-in

`POST /api/v1/auth/passkeys/login/options`

**Response codes:** 200, 403, 413, 415, 429, 500, 503.

**Request**

```http
POST /api/v1/auth/passkeys/login/options HTTP/1.1
Host: localhost:8080
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"ceremonyToken":"<ceremony-token>","optionsJSON":{"challenge":"<base64url-challenge>","rpId":"localhost","timeout":300000,"userVerification":"required"}}
```

## 22. Finish passkey sign-in

`POST /api/v1/auth/passkeys/login/verify`

**Response codes:** 200, 400, 403, 413, 415, 422, 429, 500, 503.

Send the credential returned by the browser WebAuthn API. A verified passkey completes sign-in without a separate authenticator code.

**Request**

```http
POST /api/v1/auth/passkeys/login/verify HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"ceremonyToken":"<ceremony-token>","credential":{"id":"<credential-id>","rawId":"<credential-id>","type":"public-key","response":{"clientDataJSON":"<base64url-client-data>","authenticatorData":"<base64url-authenticator-data>","signature":"<base64url-signature>","userHandle":"<base64url-user-handle>"},"clientExtensionResults":{},"authenticatorAttachment":"platform"}}
```

**Response**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_refresh=<refresh-token>; Path=/api/v1/auth; Max-Age=2592000; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"<access-jwt>","user":{"id":"2","email":"operator@example.com","role":"operator"}}
```

## 23. List configured OAuth providers

`GET /api/v1/auth/providers`

**Response codes:** 200, 403, 413, 415, 500.

**Request**

```http
GET /api/v1/auth/providers HTTP/1.1
Host: localhost:8080
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"id":"github","name":"GitHub","loginUrl":"/auth/oauth/github"},{"id":"google","name":"Google","loginUrl":"/auth/oauth/google"}]
```

## 24. Refresh access token

`POST /api/v1/auth/refresh`

**Response codes:** 200, 401, 403, 413, 415, 500, 503.

**Request**

```http
POST /api/v1/auth/refresh HTTP/1.1
Host: localhost:8080
Cookie: uptaris_refresh=<refresh-token>
```

**Response**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_refresh=<refresh-token>; Path=/api/v1/auth; Max-Age=2592000; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"<access-jwt>","user":{"id":"2","email":"operator@example.com","role":"operator"}}
```

## 25. Register account

`POST /api/v1/auth/register`

**Response codes:** 201, 400, 403, 409, 413, 415, 422, 429, 500, 503.

**Request**

```http
POST /api/v1/auth/register HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"email":"viewer@example.com","password":"UptarisDemo!2026"}
```

**Response**

```http
HTTP/1.1 201 Created
Location: /api/v1/auth/me
Content-Type: application/json

{"id":"4","email":"viewer@example.com","role":"viewer"}
```

## 26. Cancel pending two-factor sign-in

`POST /api/v1/auth/two-factor/cancel`

**Response codes:** 204, 403, 413, 415, 429, 500, 503.

**Request**

```http
POST /api/v1/auth/two-factor/cancel HTTP/1.1
Host: localhost:8080
Cookie: uptaris_two_factor=<challenge-token>
```

**Response**

```http
HTTP/1.1 204 No Content
Set-Cookie: uptaris_two_factor=; Path=/api/v1/auth/two-factor; Max-Age=0; HttpOnly; SameSite=Lax
```

## 27. Complete two-factor sign-in

`POST /api/v1/auth/two-factor/verify`

**Response codes:** 200, 400, 403, 404, 413, 415, 422, 429, 500, 503.

For a recovery code, set backupCode to true. A challenge allows up to five attempts and expires after five minutes.

**Request**

```http
POST /api/v1/auth/two-factor/verify HTTP/1.1
Host: localhost:8080
Cookie: uptaris_two_factor=<challenge-token>
Content-Type: application/json

{"code":"123456","backupCode":false}
```

**Response**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_refresh=<refresh-token>; Path=/api/v1/auth; Max-Age=2592000; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"<access-jwt>","user":{"id":"2","email":"operator@example.com","role":"operator"}}
```

## 28. Get owner-scoped dashboard

`GET /api/v1/dashboard`

**Response codes:** 200, 401, 403, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/dashboard HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"servers":5,"monitors":5,"openIncidents":1}
```

## 29. List accessible incidents across servers

`GET /api/v1/incidents`

**Response codes:** 200, 400, 401, 403, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/incidents?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z","resolvedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z","serverId":"1","monitorName":"Public API"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/incidents?page=1&pageSize=20","next":null,"previous":null}}
```

## 30. List servers

`GET /api/v1/servers`

**Response codes:** 200, 400, 401, 403, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/servers?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"1","ownerId":"2","name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"up","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/servers?page=1&pageSize=20","next":null,"previous":null}}
```

## 31. Create server

`POST /api/v1/servers`

**Response codes:** 201, 400, 401, 403, 413, 415, 422, 500, 503.

**Request**

```http
POST /api/v1/servers HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"up"}
```

**Response**

```http
HTTP/1.1 201 Created
Location: /api/v1/servers/1
Content-Type: application/json

{"id":"1","ownerId":"2","name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"up","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 32. Delete server and descendants

`DELETE /api/v1/servers/{serverId}`

**Response codes:** 204, 400, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
DELETE /api/v1/servers/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 204 No Content
```

## 33. Get server

`GET /api/v1/servers/{serverId}`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/servers/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":{"id":"1","ownerId":"2","name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"up","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"},"_links":{"self":"/api/v1/servers/1","monitors":"/api/v1/servers/1/monitors"}}
```

## 34. Update server

`PATCH /api/v1/servers/{serverId}`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Request**

```http
PATCH /api/v1/servers/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"status":"paused"}
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"1","ownerId":"2","name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"paused","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 35. List server monitors

`GET /api/v1/servers/{serverId}/monitors`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/servers/1/monitors?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"1","serverId":"1","name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":60,"expectedHealth":"200","status":"up","lastCheckedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/servers/1/monitors?page=1&pageSize=20","next":null,"previous":null}}
```

## 36. Create server monitor

`POST /api/v1/servers/{serverId}/monitors`

**Response codes:** 201, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Request**

```http
POST /api/v1/servers/1/monitors HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":60,"expectedHealth":"200","status":"up"}
```

**Response**

```http
HTTP/1.1 201 Created
Location: /api/v1/servers/1/monitors/1
Content-Type: application/json

{"id":"1","serverId":"1","name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":60,"expectedHealth":"200","status":"up","lastCheckedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 37. Delete monitor and incidents

`DELETE /api/v1/servers/{serverId}/monitors/{monitorId}`

**Response codes:** 204, 400, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
DELETE /api/v1/servers/1/monitors/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 204 No Content
```

## 38. Get monitor

`GET /api/v1/servers/{serverId}/monitors/{monitorId}`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/servers/1/monitors/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":{"id":"1","serverId":"1","name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":60,"expectedHealth":"200","status":"up","lastCheckedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"},"_links":{"self":"/api/v1/servers/1/monitors/1","incidents":"/api/v1/servers/1/monitors/1/incidents"}}
```

## 39. Update monitor

`PATCH /api/v1/servers/{serverId}/monitors/{monitorId}`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Request**

```http
PATCH /api/v1/servers/1/monitors/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"intervalSeconds":120}
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"1","serverId":"1","name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":120,"expectedHealth":"200","status":"up","lastCheckedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 40. List monitor incidents

`GET /api/v1/servers/{serverId}/monitors/{monitorId}/incidents`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/servers/1/monitors/1/incidents?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z","resolvedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/servers/1/monitors/1/incidents?page=1&pageSize=20","next":null,"previous":null}}
```

## 41. Create monitor incident

`POST /api/v1/servers/{serverId}/monitors/{monitorId}/incidents`

**Response codes:** 201, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Request**

```http
POST /api/v1/servers/1/monitors/1/incidents HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z"}
```

**Response**

```http
HTTP/1.1 201 Created
Location: /api/v1/servers/1/monitors/1/incidents/1
Content-Type: application/json

{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z","resolvedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 42. Delete incident

`DELETE /api/v1/servers/{serverId}/monitors/{monitorId}/incidents/{incidentId}`

**Response codes:** 204, 400, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
DELETE /api/v1/servers/1/monitors/1/incidents/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 204 No Content
```

## 43. Get incident

`GET /api/v1/servers/{serverId}/monitors/{monitorId}/incidents/{incidentId}`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/servers/1/monitors/1/incidents/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z","resolvedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"},"_links":{"self":"/api/v1/servers/1/monitors/1/incidents/1"}}
```

## 44. Update incident

`PATCH /api/v1/servers/{serverId}/monitors/{monitorId}/incidents/{incidentId}`

**Response codes:** 200, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Request**

```http
PATCH /api/v1/servers/1/monitors/1/incidents/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"status":"resolved","resolvedAt":"2026-09-27T10:15:00Z"}
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"resolved","startedAt":"2026-09-27T10:00:00Z","resolvedAt":"2026-09-27T10:15:00Z","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 45. Get public aggregate status

`GET /api/v1/status`

**Response codes:** 200, 403, 413, 415, 500, 503.

**Request**

```http
GET /api/v1/status HTTP/1.1
Host: localhost:8080
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"servers":5,"monitors":5,"openIncidents":1}
```

## 46. Check database availability

`GET /healthz`

**Response codes:** 200, 503, 403, 413, 500.

**Request**

```http
GET /healthz HTTP/1.1
Host: localhost:8080
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"ok"}
```

---

[Report](Project-Report) · [Lietuviškai](API-Reference-lt-LT)
