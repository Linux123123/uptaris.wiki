# API aprašas

45 programos operacijos naudoja prefiksą `/api/v1`. Duomenų bazės pasiekiamumo metodas `/healthz` yra už šio prefikso ribų.

[OpenAPI 3.1 — api-spec.yaml](https://github.com/Linux123123/uptaris/blob/main/api-spec.yaml)

Pavyzdžiai iliustraciniai. `<access-jwt>`, slapukai, OAuth kodai ir WebAuthn reikšmės keičiami prisijungimo metu gautomis reikšmėmis. Prieigos raktų kriptografinius duomenis sukuria naršyklė. JSON laukų pavadinimai ir klaidų tekstai palikti tokie, kokius naudoja API.

## Prieiga ir sąrašai

Stebėtojas skaito savo duomenis, operatorius juos valdo, administratorius valdo visų naudotojų duomenis. Hierarchinio kelio monitorius turi priklausyti nurodytam serveriui, o incidentas – monitoriui. Sąrašų parametrai: `page` (nuo 1) ir `pageSize` (1–100, numatyta 20). Serveriai filtruojami pagal `status`, monitoriai – `status` ir `type`, incidentai – `status` ir `severity`.

## Atsako kodai

| Kodas | Reikšmė |
| --- | --- |
| 200 | Grąžinti duomenys. |
| 201 | Išteklius sukurtas. |
| 204 | Veiksmas atliktas; atsako turinio nėra. |
| 302 | Nukreipimas; adresas pateiktas Location. |
| 400 | Netaisyklingas JSON, ID arba užklausos parametras. |
| 401 | Trūksta autentifikavimo arba jis negalioja. |
| 403 | Neleistina rolė arba užklausos kilmė. |
| 404 | Išteklius nerastas arba neprieinamas. |
| 409 | Konfliktas su paskyros būsena. |
| 413 | Turinys viršija 64 KiB. |
| 415 | Pateikto turinio tipas nėra application/json. |
| 422 | Netinkami laukai arba patvirtinimo duomenys. |
| 429 | Viršyta užklausų riba arba laikinai užblokuoti kodo bandymai. |
| 500 | Netikėta vidinė klaida. |
| 503 | Nepasiekiama duomenų bazė arba trūksta būtinos konfigūracijos. |

Kiekvieno metodo kodai pateikti prie jo pavyzdžio. 413 ir 415 gali būti grąžinti ir skaitymo metodui, jei jam siunčiamas neleistinas turinys. CORS atmesta užklausa gali grąžinti 403 be JSON. Kitų klaidų pavyzdžiai pateikti `api-spec.yaml`.

```json
{"error":{"code":"not_found","message":"resource not found"}}
```

## 1. Gauti paskyros prisijungimo nustatymus

`GET /api/v1/account`

**Atsako kodai:** 200, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/account HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"email":"operator@example.com","hasPassword":true,"providers":[{"id":"github","name":"GitHub","available":true,"connected":false},{"id":"google","name":"Google","available":true,"connected":true}],"twoFactorEnabled":false,"backupCodesRemaining":0}
```

## 2. Gauti paskyros prieigos raktus

`GET /api/v1/account/passkeys`

**Atsako kodai:** 200, 401, 403, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/account/passkeys HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"id":"1","name":"Work laptop","createdAt":"2026-09-27T10:00:00Z","lastUsedAt":null}]
```

## 3. Pradėti prieigos rakto registravimą

`POST /api/v1/account/passkeys/options`

**Atsako kodai:** 200, 401, 403, 404, 413, 415, 429, 500, 503.

**Užklausa**

```http
POST /api/v1/account/passkeys/options HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"ceremonyToken":"<ceremony-token>","optionsJSON":{"challenge":"<base64url-challenge>","rp":{"id":"localhost","name":"Uptaris"},"user":{"id":"<base64url-user-handle>","name":"operator@example.com","displayName":"operator@example.com"},"pubKeyCredParams":[{"type":"public-key","alg":-7},{"type":"public-key","alg":-257}],"timeout":300000,"attestation":"none","authenticatorSelection":{"residentKey":"required","requireResidentKey":true,"userVerification":"required"},"excludeCredentials":[]}}
```

## 4. Užbaigti prieigos rakto registravimą

`POST /api/v1/account/passkeys/verify`

**Atsako kodai:** 201, 400, 401, 403, 404, 413, 415, 422, 429, 500, 503.

Siunčiamas naršyklės registravimo objektas ir iš /account/passkeys/options gauta ceremonyToken reikšmė.

**Užklausa**

```http
POST /api/v1/account/passkeys/verify HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"ceremonyToken":"<ceremony-token>","name":"Work laptop","credential":{"id":"<credential-id>","rawId":"<credential-id>","type":"public-key","response":{"clientDataJSON":"<base64url-client-data>","attestationObject":"<base64url-attestation>","transports":["internal"]},"clientExtensionResults":{},"authenticatorAttachment":"platform"}}
```

**Atsakymas**

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"id":"1","name":"Work laptop","createdAt":"2026-09-27T10:00:00Z","lastUsedAt":null}
```

## 5. Pašalinti prieigos raktą

`DELETE /api/v1/account/passkeys/{id}`

**Atsako kodai:** 204, 400, 401, 403, 404, 409, 413, 415, 429, 500, 503.

Paskutinio veikiančio prisijungimo būdo pašalinti negalima.

**Užklausa**

```http
DELETE /api/v1/account/passkeys/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
```

## 6. Nustatyti arba pakeisti slaptažodį

`PUT /api/v1/account/password`

**Atsako kodai:** 204, 400, 401, 403, 404, 409, 413, 415, 422, 429, 500, 503.

Esamas slaptažodis būtinas, jei paskyra jį jau turi. Kitos sesijos atšaukiamos.

**Užklausa**

```http
PUT /api/v1/account/password HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"currentPassword":"UptarisDemo!2026","newPassword":"UpdatedDemo!2026"}
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
```

## 7. Sugeneruoti naujus atsarginius kodus

`POST /api/v1/account/two-factor/backup-codes`

**Atsako kodai:** 200, 400, 401, 403, 404, 409, 413, 415, 422, 429, 500, 503.

Reikalingas esamas slaptažodis, jei nustatytas, ir galiojantis antrasis veiksnys. Ankstesni atsarginiai kodai nebegalioja, kitos sesijos atšaukiamos.

**Užklausa**

```http
POST /api/v1/account/two-factor/backup-codes HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"currentPassword":"UptarisDemo!2026","code":"123456","backupCode":false}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"backupCodes":["00001-a1b2c-d3e4f-56789","00002-a1b2c-d3e4f-56789","00003-a1b2c-d3e4f-56789","00004-a1b2c-d3e4f-56789","00005-a1b2c-d3e4f-56789","00006-a1b2c-d3e4f-56789","00007-a1b2c-d3e4f-56789","00008-a1b2c-d3e4f-56789","00009-a1b2c-d3e4f-56789","0000a-a1b2c-d3e4f-56789"]}
```

## 8. Patvirtinti autentifikavimo programėlės susiejimą

`POST /api/v1/account/two-factor/confirm`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 422, 429, 500, 503.

Naudojamas programėlės kodas; atsarginis kodas netinka. Dešimt atsarginių kodų pateikiami vieną kartą, kitos sesijos atšaukiamos.

**Užklausa**

```http
POST /api/v1/account/two-factor/confirm HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"code":"123456","backupCode":false}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"backupCodes":["00001-a1b2c-d3e4f-56789","00002-a1b2c-d3e4f-56789","00003-a1b2c-d3e4f-56789","00004-a1b2c-d3e4f-56789","00005-a1b2c-d3e4f-56789","00006-a1b2c-d3e4f-56789","00007-a1b2c-d3e4f-56789","00008-a1b2c-d3e4f-56789","00009-a1b2c-d3e4f-56789","0000a-a1b2c-d3e4f-56789"]}
```

## 9. Išjungti dviejų veiksnių autentifikavimą

`POST /api/v1/account/two-factor/disable`

**Atsako kodai:** 204, 400, 401, 403, 404, 409, 413, 415, 422, 429, 500, 503.

Reikalingas esamas slaptažodis, jei nustatytas, ir galiojantis antrasis veiksnys. Pašalinamas programėlės susiejimas bei atsarginiai kodai, kitos sesijos atšaukiamos.

**Užklausa**

```http
POST /api/v1/account/two-factor/disable HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"currentPassword":"UptarisDemo!2026","code":"123456","backupCode":false}
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
```

## 10. Pradėti autentifikavimo programėlės susiejimą

`POST /api/v1/account/two-factor/setup`

**Atsako kodai:** 200, 400, 401, 403, 404, 409, 413, 415, 422, 429, 500, 503.

Reikalingas sukonfigūruotas šifravimo raktas. Susiejimą reikia patvirtinti per dešimt minučių.

**Užklausa**

```http
POST /api/v1/account/two-factor/setup HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"currentPassword":"UptarisDemo!2026"}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"secret":"JBSWY3DPEHPK3PXP","uri":"otpauth://totp/Uptaris:operator%40example.com?issuer=Uptaris&secret=JBSWY3DPEHPK3PXP","expiresAt":"2026-09-27T10:10:00Z"}
```

## 11. Gauti naudotojų sąrašą

`GET /api/v1/admin/users`

**Atsako kodai:** 200, 400, 401, 403, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/admin/users?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"2","email":"operator@example.com","role":"operator","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/admin/users?page=1&pageSize=20","next":null,"previous":null}}
```

## 12. Pašalinti naudotoją ir atšaukti jo sesijas

`DELETE /api/v1/admin/users/{userId}`

**Atsako kodai:** 204, 400, 401, 403, 404, 409, 413, 415, 500, 503.

**Užklausa**

```http
DELETE /api/v1/admin/users/2 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
```

## 13. Pakeisti naudotojo rolę

`PATCH /api/v1/admin/users/{userId}`

**Atsako kodai:** 200, 400, 401, 403, 404, 409, 413, 415, 422, 500, 503.

**Užklausa**

```http
PATCH /api/v1/admin/users/2 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"role":"operator"}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"2","email":"operator@example.com","role":"operator","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 14. Prisijungti

`POST /api/v1/auth/login`

**Atsako kodai:** 200, 400, 401, 403, 413, 415, 422, 429, 500, 503.

Įjungus dviejų veiksnių autentifikavimą, 200 atsakyme grąžinama {"twoFactorRequired":true} ir nustatomas uptaris_two_factor slapukas; prieigos žetonas dar neišduodamas.

**Užklausa**

```http
POST /api/v1/auth/login HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"email":"operator@example.com","password":"UptarisDemo!2026"}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_refresh=<refresh-token>; Path=/api/v1/auth; Max-Age=2592000; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"<access-jwt>","user":{"id":"2","email":"operator@example.com","role":"operator"}}
```

## 15. Atsijungti

`POST /api/v1/auth/logout`

**Atsako kodai:** 204, 401, 403, 413, 415, 500, 503.

**Užklausa**

```http
POST /api/v1/auth/logout HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
Set-Cookie: uptaris_refresh=; Path=/api/v1/auth; Max-Age=0; HttpOnly; SameSite=Lax
```

## 16. Gauti prisijungusio naudotojo duomenis

`GET /api/v1/auth/me`

**Atsako kodai:** 200, 401, 403, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/auth/me HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"2","email":"operator@example.com","role":"operator"}
```

## 17. Pradėti prisijungimą per OAuth

`GET /api/v1/auth/oauth/{provider}`

**Atsako kodai:** 302, 403, 413, 415, 429, 500, 503.

**Užklausa**

```http
GET /api/v1/auth/oauth/github HTTP/1.1
Host: localhost:8080
```

**Atsakymas**

```http
HTTP/1.1 302 Found
Location: https://github.com/login/oauth/authorize?client_id=example&state=example-state
Set-Cookie: uptaris_oauth_state=example-state|login; Path=/api/v1/auth/oauth; Max-Age=600; HttpOnly; SameSite=Lax
```

## 18. Užbaigti prisijungimą arba paskyros susiejimą per OAuth

`GET /api/v1/auth/oauth/{provider}/callback`

**Atsako kodai:** 302, 403, 413, 415, 429, 500.

Teikėjas ir naršyklė perduoda code, state ir atitinkamą būsenos slapuką. Sėkmės atveju nukreipiama į /oauth/callback, /two-factor arba /app/settings; nesėkmės atveju perduodamas oauth_error.

**Užklausa**

```http
GET /api/v1/auth/oauth/github/callback?code=example-code&state=example-state HTTP/1.1
Host: localhost:8080
Cookie: uptaris_oauth_state=example-state|login
```

**Atsakymas**

```http
HTTP/1.1 302 Found
Location: http://localhost:5173/oauth/callback
```

## 19. Atsieti OAuth paskyrą

`DELETE /api/v1/auth/oauth/{provider}/link`

**Atsako kodai:** 204, 401, 403, 404, 409, 413, 415, 500, 503.

Paskutinio veikiančio prisijungimo būdo pašalinti negalima.

**Užklausa**

```http
DELETE /api/v1/auth/oauth/github/link HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
```

## 20. Pradėti OAuth paskyros susiejimą

`POST /api/v1/auth/oauth/{provider}/link`

**Atsako kodai:** 200, 401, 403, 413, 415, 429, 500, 503.

**Užklausa**

```http
POST /api/v1/auth/oauth/github/link HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_oauth_state=example-state|link; Path=/api/v1/auth/oauth; Max-Age=600; HttpOnly; SameSite=Lax
Content-Type: application/json

{"authorizeUrl":"https://github.com/login/oauth/authorize?client_id=example&state=example-state"}
```

## 21. Pradėti prisijungimą prieigos raktu

`POST /api/v1/auth/passkeys/login/options`

**Atsako kodai:** 200, 403, 413, 415, 429, 500, 503.

**Užklausa**

```http
POST /api/v1/auth/passkeys/login/options HTTP/1.1
Host: localhost:8080
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"ceremonyToken":"<ceremony-token>","optionsJSON":{"challenge":"<base64url-challenge>","rpId":"localhost","timeout":300000,"userVerification":"required"}}
```

## 22. Užbaigti prisijungimą prieigos raktu

`POST /api/v1/auth/passkeys/login/verify`

**Atsako kodai:** 200, 400, 403, 413, 415, 422, 429, 500, 503.

Siunčiamas naršyklės WebAuthn API grąžintas objektas. Patvirtinus prieigos raktą, papildomo programėlės kodo nereikia.

**Užklausa**

```http
POST /api/v1/auth/passkeys/login/verify HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"ceremonyToken":"<ceremony-token>","credential":{"id":"<credential-id>","rawId":"<credential-id>","type":"public-key","response":{"clientDataJSON":"<base64url-client-data>","authenticatorData":"<base64url-authenticator-data>","signature":"<base64url-signature>","userHandle":"<base64url-user-handle>"},"clientExtensionResults":{},"authenticatorAttachment":"platform"}}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_refresh=<refresh-token>; Path=/api/v1/auth; Max-Age=2592000; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"<access-jwt>","user":{"id":"2","email":"operator@example.com","role":"operator"}}
```

## 23. Gauti sukonfigūruotus OAuth teikėjus

`GET /api/v1/auth/providers`

**Atsako kodai:** 200, 403, 413, 415, 500.

**Užklausa**

```http
GET /api/v1/auth/providers HTTP/1.1
Host: localhost:8080
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"id":"github","name":"GitHub","loginUrl":"/auth/oauth/github"},{"id":"google","name":"Google","loginUrl":"/auth/oauth/google"}]
```

## 24. Atnaujinti prieigos žetoną

`POST /api/v1/auth/refresh`

**Atsako kodai:** 200, 401, 403, 413, 415, 500, 503.

**Užklausa**

```http
POST /api/v1/auth/refresh HTTP/1.1
Host: localhost:8080
Cookie: uptaris_refresh=<refresh-token>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_refresh=<refresh-token>; Path=/api/v1/auth; Max-Age=2592000; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"<access-jwt>","user":{"id":"2","email":"operator@example.com","role":"operator"}}
```

## 25. Užregistruoti paskyrą

`POST /api/v1/auth/register`

**Atsako kodai:** 201, 400, 403, 409, 413, 415, 422, 429, 500, 503.

**Užklausa**

```http
POST /api/v1/auth/register HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"email":"viewer@example.com","password":"UptarisDemo!2026"}
```

**Atsakymas**

```http
HTTP/1.1 201 Created
Location: /api/v1/auth/me
Content-Type: application/json

{"id":"4","email":"viewer@example.com","role":"viewer"}
```

## 26. Atšaukti nebaigtą prisijungimą

`POST /api/v1/auth/two-factor/cancel`

**Atsako kodai:** 204, 403, 413, 415, 429, 500, 503.

**Užklausa**

```http
POST /api/v1/auth/two-factor/cancel HTTP/1.1
Host: localhost:8080
Cookie: uptaris_two_factor=<challenge-token>
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
Set-Cookie: uptaris_two_factor=; Path=/api/v1/auth/two-factor; Max-Age=0; HttpOnly; SameSite=Lax
```

## 27. Patvirtinti antrąjį autentifikavimo veiksnį

`POST /api/v1/auth/two-factor/verify`

**Atsako kodai:** 200, 400, 403, 404, 413, 415, 422, 429, 500, 503.

Naudojant atsarginį kodą, backupCode reikšmė turi būti true. Prisijungimui skiriami penki bandymai ir penkios minutės.

**Užklausa**

```http
POST /api/v1/auth/two-factor/verify HTTP/1.1
Host: localhost:8080
Cookie: uptaris_two_factor=<challenge-token>
Content-Type: application/json

{"code":"123456","backupCode":false}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Set-Cookie: uptaris_refresh=<refresh-token>; Path=/api/v1/auth; Max-Age=2592000; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"<access-jwt>","user":{"id":"2","email":"operator@example.com","role":"operator"}}
```

## 28. Gauti naudotojui prieinamų duomenų suvestinę

`GET /api/v1/dashboard`

**Atsako kodai:** 200, 401, 403, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/dashboard HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"servers":5,"monitors":5,"openIncidents":1}
```

## 29. Gauti prieinamų serverių incidentus

`GET /api/v1/incidents`

**Atsako kodai:** 200, 400, 401, 403, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/incidents?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z","resolvedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z","serverId":"1","monitorName":"Public API"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/incidents?page=1&pageSize=20","next":null,"previous":null}}
```

## 30. Gauti serverių sąrašą

`GET /api/v1/servers`

**Atsako kodai:** 200, 400, 401, 403, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/servers?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"1","ownerId":"2","name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"up","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/servers?page=1&pageSize=20","next":null,"previous":null}}
```

## 31. Sukurti serverį

`POST /api/v1/servers`

**Atsako kodai:** 201, 400, 401, 403, 413, 415, 422, 500, 503.

**Užklausa**

```http
POST /api/v1/servers HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"up"}
```

**Atsakymas**

```http
HTTP/1.1 201 Created
Location: /api/v1/servers/1
Content-Type: application/json

{"id":"1","ownerId":"2","name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"up","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 32. Pašalinti serverį, jo monitorius ir incidentus

`DELETE /api/v1/servers/{serverId}`

**Atsako kodai:** 204, 400, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
DELETE /api/v1/servers/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
```

## 33. Gauti serverį

`GET /api/v1/servers/{serverId}`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/servers/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":{"id":"1","ownerId":"2","name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"up","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"},"_links":{"self":"/api/v1/servers/1","monitors":"/api/v1/servers/1/monitors"}}
```

## 34. Atnaujinti serverį

`PATCH /api/v1/servers/{serverId}`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Užklausa**

```http
PATCH /api/v1/servers/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"status":"paused"}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"1","ownerId":"2","name":"Vilnius API","address":"10.20.0.10","operatingSystem":"Ubuntu 24.04","description":"Customer API server","status":"paused","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 35. Gauti serverio monitorius

`GET /api/v1/servers/{serverId}/monitors`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/servers/1/monitors?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"1","serverId":"1","name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":60,"expectedHealth":"200","status":"up","lastCheckedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/servers/1/monitors?page=1&pageSize=20","next":null,"previous":null}}
```

## 36. Sukurti serverio monitorių

`POST /api/v1/servers/{serverId}/monitors`

**Atsako kodai:** 201, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Užklausa**

```http
POST /api/v1/servers/1/monitors HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":60,"expectedHealth":"200","status":"up"}
```

**Atsakymas**

```http
HTTP/1.1 201 Created
Location: /api/v1/servers/1/monitors/1
Content-Type: application/json

{"id":"1","serverId":"1","name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":60,"expectedHealth":"200","status":"up","lastCheckedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 37. Pašalinti monitorių ir jo incidentus

`DELETE /api/v1/servers/{serverId}/monitors/{monitorId}`

**Atsako kodai:** 204, 400, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
DELETE /api/v1/servers/1/monitors/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
```

## 38. Gauti monitorių

`GET /api/v1/servers/{serverId}/monitors/{monitorId}`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/servers/1/monitors/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":{"id":"1","serverId":"1","name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":60,"expectedHealth":"200","status":"up","lastCheckedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"},"_links":{"self":"/api/v1/servers/1/monitors/1","incidents":"/api/v1/servers/1/monitors/1/incidents"}}
```

## 39. Atnaujinti monitorių

`PATCH /api/v1/servers/{serverId}/monitors/{monitorId}`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Užklausa**

```http
PATCH /api/v1/servers/1/monitors/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"intervalSeconds":120}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"1","serverId":"1","name":"Public API","type":"http","target":"https://api.example.com/health","intervalSeconds":120,"expectedHealth":"200","status":"up","lastCheckedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 40. Gauti monitoriaus incidentus

`GET /api/v1/servers/{serverId}/monitors/{monitorId}/incidents`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/servers/1/monitors/1/incidents?page=1&pageSize=20 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z","resolvedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1},"links":{"self":"/api/v1/servers/1/monitors/1/incidents?page=1&pageSize=20","next":null,"previous":null}}
```

## 41. Sukurti monitoriaus incidentą

`POST /api/v1/servers/{serverId}/monitors/{monitorId}/incidents`

**Atsako kodai:** 201, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Užklausa**

```http
POST /api/v1/servers/1/monitors/1/incidents HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z"}
```

**Atsakymas**

```http
HTTP/1.1 201 Created
Location: /api/v1/servers/1/monitors/1/incidents/1
Content-Type: application/json

{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z","resolvedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 42. Pašalinti incidentą

`DELETE /api/v1/servers/{serverId}/monitors/{monitorId}/incidents/{incidentId}`

**Atsako kodai:** 204, 400, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
DELETE /api/v1/servers/1/monitors/1/incidents/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 204 No Content
```

## 43. Gauti incidentą

`GET /api/v1/servers/{serverId}/monitors/{monitorId}/incidents/{incidentId}`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/servers/1/monitors/1/incidents/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"open","startedAt":"2026-09-27T10:00:00Z","resolvedAt":null,"createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"},"_links":{"self":"/api/v1/servers/1/monitors/1/incidents/1"}}
```

## 44. Atnaujinti incidentą

`PATCH /api/v1/servers/{serverId}/monitors/{monitorId}/incidents/{incidentId}`

**Atsako kodai:** 200, 400, 401, 403, 404, 413, 415, 422, 500, 503.

**Užklausa**

```http
PATCH /api/v1/servers/1/monitors/1/incidents/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-jwt>
Content-Type: application/json

{"status":"resolved","resolvedAt":"2026-09-27T10:15:00Z"}
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"1","monitorId":"1","title":"API unavailable","description":"Requests time out.","severity":"high","status":"resolved","startedAt":"2026-09-27T10:00:00Z","resolvedAt":"2026-09-27T10:15:00Z","createdAt":"2026-09-27T10:00:00Z","updatedAt":"2026-09-27T10:00:00Z"}
```

## 45. Gauti viešą būsenos suvestinę

`GET /api/v1/status`

**Atsako kodai:** 200, 403, 413, 415, 500, 503.

**Užklausa**

```http
GET /api/v1/status HTTP/1.1
Host: localhost:8080
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"servers":5,"monitors":5,"openIncidents":1}
```

## 46. Patikrinti duomenų bazės pasiekiamumą

`GET /healthz`

**Atsako kodai:** 200, 503, 403, 413, 500.

**Užklausa**

```http
GET /healthz HTTP/1.1
Host: localhost:8080
```

**Atsakymas**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"ok"}
```

---

[Ataskaita](Project-Report-lt-LT) · [English](API-Reference)
