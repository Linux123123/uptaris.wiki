# API aprašas

Visi lentelės keliai prasideda `/api/v1`. Yra 26 programos operacijos, iš jų 15 – serverių, monitorių ir incidentų CRUD bei sąrašų gavimo operacijos.

| Metodai | Kelias | Paskirtis | Sėkmės kodai |
| --- | --- | --- | --- |
| POST | `/auth/register` | Užregistruoti stebėtoją | 201 |
| POST | `/auth/login` | Prisijungti ir sukurti sesiją | 200 |
| POST | `/auth/refresh` | Pakeisti atnaujinimo slapuką ir išduoti prieigos žetoną | 200 |
| POST | `/auth/logout` | Atšaukti esamą sesiją | 204 |
| GET | `/auth/me` | Gauti esamą naudotoją | 200 |
| GET | `/status` | Vieši įrašytų duomenų skaičiai | 200 |
| GET | `/dashboard` | Naudotojui prieinamų išteklių skaičiai | 200 |
| GET, POST | `/servers` | Gauti serverių sąrašą arba sukurti serverį | 200 / 201 |
| GET, PATCH, DELETE | `/servers/{serverId}` | Gauti, keisti arba šalinti serverį | 200 / 200 / 204 |
| GET, POST | `/servers/{serverId}/monitors` | Gauti serverio monitorius arba sukurti monitorių | 200 / 201 |
| GET, PATCH, DELETE | `/servers/{serverId}/monitors/{monitorId}` | Gauti, keisti arba šalinti monitorių | 200 / 200 / 204 |
| GET, POST | `/servers/{serverId}/monitors/{monitorId}/incidents` | Gauti monitoriaus incidentus arba sukurti incidentą | 200 / 201 |
| GET, PATCH, DELETE | `/servers/{serverId}/monitors/{monitorId}/incidents/{incidentId}` | Gauti, keisti arba šalinti incidentą | 200 / 200 / 204 |
| GET | `/incidents` | Gauti visų prieinamų serverių incidentus | 200 |
| GET | `/admin/users` | Administratoriui gauti naudotojų sąrašą | 200 |
| PATCH, DELETE | `/admin/users/{userId}` | Pakeisti rolę arba pašalinti naudotoją | 200 / 204 |

## Apimtis, puslapiavimas ir klaidos

Stebėtojas skaito savo išteklius, operatorius juos keičia, administratorius valdo visus. Antrinio objekto ID turi priklausyti URL nurodytam tėviniam objektui. Neprieinamas arba neegzistuojantis dalykinės srities objektas grąžina 404.

Sąrašai priima `page` ir `pageSize` (1–100). Serveriai filtruojami pagal `status`, monitoriai – pagal `status` ir `type`, incidentai – pagal `status` ir `severity`. Atsakymas turi `data`, `pagination` ir `links` (`self`, `next`, `previous`). Vieno objekto peržiūra turi `data` ir `_links`.

Įvesties ir prieigos klaidos naudoja 400, 401, 403, 404, 409, 413, 415, 422 ir 429 kodus. Duomenų bazės sutrikimas grąžina 503. Klaidos forma: `{"error":{"code":"not_found","message":"server not found"}}`. Netikėta vidinė serverio klaida gali grąžinti 500; sėkmės ir klaidų scenarijai tikrinami rankiniu būdu per „Swagger UI“.

## Pavyzdys ir specifikacija

Monitoriaus kūrimo turinys:

```json
{
  "name": "Public API",
  "type": "http",
  "target": "https://api.example.com/health",
  "intervalSeconds": 60,
  "expectedHealth": "200"
}
```

`POST /servers/{serverId}/monitors` grąžina 201, sukurtą objektą ir `Location` antraštę. Nulinis intervalas grąžina 422, netaisyklingas JSON – 400, neegzistuojantis serveris – 404. Tai rankiniu būdu valdoma konfigūracija; tinklo užklausa nevykdoma.

[OpenAPI YAML](https://github.com/Linux123123/uptaris/blob/main/backend/openapi/swagger.yaml) pateikia schemas ir pavyzdžius. Veikiančiame API „Swagger UI“ pasiekiama keliu `/swagger/index.html`. `/healthz` grąžina 200, kai pasiekiama duomenų bazė, arba 503, kai ji nepasiekiama.

Visų 26 operacijų rankinio tikrinimo eiga pateikta [testavimo instrukcijoje](https://github.com/Linux123123/uptaris/blob/main/docs/testing.md). „Authorize“ lange įklijuokite tik JWT reikšmę; „Swagger UI“ automatiškai prideda `Bearer ` prefiksą. Instrukcijoje taip pat aprašyta ilgo galiojimo API tikrinimo žetono komanda.

---

[Pradžia](Home-lt-LT) · [Architektūra](Architecture-lt-LT) · [English](API-Reference)
