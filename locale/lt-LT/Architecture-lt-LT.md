# Architektūra

## Programos struktūra

„Uptaris“ sudaro statinė „React“ sąsaja, „Go/Gin“ JSON API ir „PostgreSQL“ duomenų bazė. Sąsaja kreipiasi į `/api/v1`, o duomenų saugojimą valdo GORM. „OpenAPI“ aprašas generuojamas iš užklausų apdorojimo funkcijų anotacijų ir pateikiamas per „Swagger UI“.

| Sritis | Paskirtis |
| --- | --- |
| `frontend/src/routes` | Maršrutų parametrai, URL filtrai, duomenų užklausos ir puslapių sudarymas |
| `frontend/src/components` | Po vieną savą komponentą faile; bendros formos, lentelės, filtrai, dialogai ir maketai |
| `frontend/src/components/ui` | Generuoti „shadcn“ komponentai; jų sudėtiniai failai išlaikyti |
| `frontend/src/lib` | API klientas, užklausos, autentifikacijos būsena, validacija ir bendri pasirinkimai |
| `backend/cmd` | Programos paleidimas ir priklausomybių sukūrimas |
| `backend/routers` | Tik maršrutų registracija ir tarpinės programinės įrangos prijungimas |
| `backend/internal/handlers` | HTTP užklausų apdorojimas ir operacijų iškvietimas |
| `backend/internal/middleware` | Autentifikacijos patikros, užklausų ribos, antraštės ir žurnalai |
| `backend/internal/request` | Užklausų struktūros, JSON dekodavimas, parametrų ir filtrų tikrinimas |
| `backend/internal/response` | Atsakymų struktūros, klaidų HTTP kodai ir puslapiavimo nuorodos |
| `backend/internal/inventory` | Serverių, monitorių ir incidentų užklausos, validacija bei transakcijos |
| `backend/internal/auth` | Slaptažodžiai, JWT, sesijos ir naudotojo tapatybė |
| `backend/internal/users` | Naudotojų sąrašas, rolių keitimas ir paskyrų šalinimas |
| `backend/internal/swagger` | Swagger UI statinių failų adapteris |
| `backend/internal/models` | Duomenų bazės modeliai |
| `backend/internal/database` | Duomenų bazės ryšio sukūrimas |
| `backend/internal/config` | Aplinkos konfigūracija |
| `backend/internal/observability` | Struktūriniai žurnalai ir Sentry duomenų valymas |
| `backend/openapi` | Generuoti OpenAPI failai |
| `backend/migrations` | Versijuota duomenų bazės schema |

„TanStack Router“ valdo navigaciją ir URL paieškos parametrus. „TanStack Query“ saugo serverio duomenų podėlį, „TanStack Form“ valdo įvestį, o autentifikacijos saugykla – prisijungusį naudotoją. Po pakeitimų bendra funkcija atnaujina išteklių sąrašus ir suvestinių rodiklius.

## Paketų ribos

`cmd/api` sukuria priklausomybes ir perduoda jas užklausų apdorojimo objektui. `routers` susieja kelius su jo metodais. `handlers` naudoja `request`, `response`, `middleware` ir dalykinės srities operacijas. `inventory`, `auth` ir `users` neimportuoja Gin ar HTTP paketų: priima `context.Context`, tapatybę ir duomenis, grąžina rezultatus bei klaidas.

PATCH operacijos transakcijoje užrakina ir iš naujo perskaito dabartinį įrašą, tada pritaiko bei patikrina pateiktus laukus. Lygiagretūs pakeitimai nepraranda vienas kito nesusijusių laukų. Šalinimo transakcijos lieka prie atitinkamo ištekliaus operacijų.

## Dalykinė sritis ir nuosavybė

Serveris priklauso naudotojui ir turi daug monitorių. Monitorius turi daug incidentų. Reikalaujama objektų grandinė yra **Serveris → Monitorius → Incidentas**; naudotojas į ją neįtraukiamas.

Hierarchiniai API keliai tikrina, ar antrinis objektas priklauso URL nurodytam tėviniam objektui. Stebėtojai skaito savo išteklius, operatoriai valdo savo išteklius, administratoriai – visus. Šalinant serverį ar monitorių, jo antriniai objektai pažymimi pašalintais vienoje transakcijoje. Šalinant naudotoją, sesijos atšaukiamos, o istorinė išteklių nuosavybė išsaugoma administratoriams.

## Rankinio stebėjimo apimtis

Operatoriai sąsajoje nurodo serverių ir monitorių būsenas, kuria bei atnaujina incidentus. Monitoriaus tipas, adresas, intervalas ir laukiamas rezultatas yra konfigūracijos laukai. Programa nesiunčia HTTP/TCP/ICMP užklausų ir neplanuoja automatinių patikrų. Incidentas išsprendžiamas operatoriui pakeitus jo būseną; jei pabaigos laikas nepateiktas, API jį užpildo.

Tai aiškiai suderintas pradinio projekto aprašo apimties pakeitimas. Viešame būsenos puslapyje pateikiami įrašytų duomenų bendri skaičiai, o ne nepriklausomai išmatuotas pasiekiamumas.

## Autentifikacija

Slaptažodžiai saugomi naudojant „Argon2id“ maišos reikšmes. Prieigos JWT turi naudotojo ID, rolę, sesijos ID, žetono ID, išdavėją ir galiojimo pabaigą; jis pasirašomas HS256 algoritmu. Prieigos žetonas saugomas naršyklės atmintyje. API tikrina sesiją ir duomenų bazėje esančią rolę prieš vykdydama apsaugotą užklausą.

Atnaujinimo žetonai yra atsitiktinės reikšmės, perduodamos HttpOnly slapuku. „PostgreSQL“ saugo jų maišos reikšmes. Atnaujinimo metu žetonas atominiu būdu pakeičiamas toje pačioje sesijoje. Atsijungimas, rolės pakeitimas ir paskyros pašalinimas atšaukia sesijas, todėl ankstesni prieigos žetonai atmetami. Numatytasis prieigos žetono galiojimas – 15 minučių, atnaujinimo sesijos – 30 dienų.

Perkrovusi puslapį, sąsaja atnaujina sesiją ir gauna naudotojo duomenis. Gavusi 401 atsakymą į apsaugotą užklausą, ji gali atnaujinti žetoną ir pakartoti užklausą vieną kartą. Jei atsijungimas nepavyksta, naudotojas lieka prisijungęs ir gali pakartoti sesijos atšaukimą.

## Užklausos ir grįžtamasis ryšys

API atmeta netaisyklingą JSON, nežinomus laukus, nepalaikomą turinio tipą, per didelį turinį, netinkamas reikšmes ir nepasiekiamus išteklius. Bendros funkcijos tikrina filtrus ir puslapiuoja dalykinės srities sąrašus. Duomenų bazės sutrikimų atveju grąžinamas bendras 503 atsakymas be vidinių duomenų bazės detalių.

Formos rodo validacijos ir serverio klaidas. Sėkmingi pakeitimai parodomi pranešimais, atnaujinami duomenys podėlyje. Bendra šalinimo patvirtinimo forma neleidžia kartoti vykdomos operacijos ir lieka atverta jai nepavykus. Būsenų žymos turi tekstą; spalva yra papildoma priemonė.

## Diegimas

Sąsajos diegimo vieta – „Cloudflare Pages“, adresas `uptaris.linux123123.com`. API numatyta talpinti „SparkedHost“ VPS adresu `uptaris-api.linux123123.com`. nginx priima HTTPS ir perduoda užklausas vietiniam „Go“ procesui. Duomenys saugomi „PostgreSQL“. „Sentry“ yra pasirenkamas; JSON žurnalai veikia ir be jo.

Kūrimo, testavimo, migracijų ir diegimo komandos pateiktos saugyklos [kūrimo](https://github.com/Linux123123/uptaris/blob/main/docs/development.md), [testavimo](https://github.com/Linux123123/uptaris/blob/main/docs/testing.md) ir [diegimo](https://github.com/Linux123123/uptaris/blob/main/docs/build.md) instrukcijose anglų kalba.

---

[Pradžia](Home-lt-LT) · [Projekto ataskaita](Project-Report-lt-LT) · [English](Architecture)
