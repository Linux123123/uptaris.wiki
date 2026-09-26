# Projekto „Uptaris“ ataskaita

**Autorius:** Linas Aleksandravičius, IFF-3/2  
**Modulis:** T120B165 Saityno taikomųjų programų projektavimas, Kauno technologijos universitetas  
**Peržiūros data:** 2026 m. rugsėjo 26 d.

Ataskaitoje aprašyta dabartinė realizacija ir trūkstama atsiskaitymo medžiaga. Peržiūrėti visi penki vietinio `reqs` katalogo dokumentai: `Kriterijai.txt`, `L0_Linas_Aleksandravicius.txt` ir `lab1.txt`–`lab3.txt`.

## 1. Sprendžiamas uždavinys ir apimtis

Infrastruktūros operatoriams reikia vienos vietos serverių inventoriui, paslaugų patikrų aprašams ir sutrikimams registruoti. „Uptaris“ sujungia šiuos įrašus serverio → monitoriaus → incidento hierarchija, pateikia viešą suvestinę ir valdymo sąsają prisijungusiems naudotojams.

Pradiniame apraše numatytos automatinės HTTP/TCP/ICMP patikros. Suderinta realizacijos apimtis yra rankinė: operatoriai sąsajoje keičia būsenas ir incidentus. Užduočių planuoklis, tinklo patikros ir automatinis incidentų išsprendimas neįtraukti. Vertinant pradinį aprašą, būtina atsižvelgti į šį aiškiai įvardytą pakeitimą.

## 2. Funkciniai reikalavimai

Lankytojai gali peržiūrėti viešą suvestinę, registruotis ir prisijungti. Stebėtojai gali skaityti savo inventorių, filtruoti ir puslapiuoti sąrašus bei peržiūrėti savo duomenų suvestinę. Operatoriai gali kurti, keisti ir šalinti savo išteklius. Administratoriai gali valdyti visų naudotojų išteklius, keisti roles ir šalinti naudotojus. Žr. [reikalavimus ir roles](Functional-Requirements-and-User-Roles-lt-LT).

Kiekvienas dalykinės srities objektas turi kelis laukus. Serveris aprašo adresą ir operacinę sistemą, monitorius – tipą, tikslinį adresą, intervalą ir laukiamą rezultatą, incidentas – poveikį, svarbumą, būseną ir laikus. Trys objektai sujungti ryšiais „vienas su daug“; naudotojas nėra reikalaujamos grandinės dalis.

## 3. Architektūra ir diegimas

„React/Vite“ klientas yra statinis. „TanStack Router“ valdo navigaciją, „Query“ – serverio duomenų būseną, „Form“ – įvestį. „Go/Gin“ API tikrina užklausas ir prieigą bei naudoja GORM su „PostgreSQL“. Slaptažodžiams naudojamas „Argon2id“, autentifikacijai – pasirašyti JWT ir keičiami atnaujinimo slapukai. „Sentry“ yra pasirenkamas. Žr. [architektūrą](Architecture-lt-LT).

| Diegimo vieta | Paskirtis |
| --- | --- |
| „Cloudflare Pages“ — `uptaris.linux123123.com` | Statinės sąsajos pateikimas per HTTPS |
| „SparkedHost“ VPS — `uptaris-api.linux123123.com` | nginx HTTPS tarpinis serveris ir „Go“ API procesas |
| „PostgreSQL“ VPS serveryje | Nuolatiniai programos įrašai ir sesijos |

**Diegimo diagrama:** autorius čia įterps jau parengtą UML diegimo diagramą. Ji turi atitikti naršyklę, talpinimo mazgus, nginx, „Go“ procesą, „PostgreSQL“ ir jų ryšius. Šioje ataskaitoje nauja diagrama nepateikiama.

Tarnybos ir tarpinio serverio konfigūracija tvarkoma už kodo saugyklos ribų. Publikavimas ir sėkmingos užklausos numatytais viešais adresais dar nepatikrinti. Komandos paliktos [diegimo](https://github.com/Linux123123/uptaris/blob/main/docs/build.md), [kūrimo](https://github.com/Linux123123/uptaris/blob/main/docs/development.md) ir [testavimo](https://github.com/Linux123123/uptaris/blob/main/docs/testing.md) instrukcijose.

## 4. Naudotojo sąsajos projektas

[Visi 21 sąsajos maketas](https://github.com/Linux123123/uptaris/wiki/Wireframes) apima puslapius, kūrimo ir redagavimo formas, informacijos dialogus bei šalinimo patvirtinimus. Visų maketų sąsajos tekstas pateiktas anglų kalba.

Sąsajoje naudojama tamsiai mėlyna paletė, „Geist Variable“ šriftas, SVG piktogramos ir prisitaikantis tinklelis. Vieša navigacija kompiuteryje yra horizontali, mobiliajame ekrane pakeičiama meniu mygtuku. Prisijungusio naudotojo sąsaja turi suskleidžiamą šoninį meniu. Formose naudojami teksto laukai, teksto sritys, pasirinkimų sąrašai ir skaitinės įvesties valdikliai. Kūrimo, keitimo ir šalinimo operacijos pateikiamos dialoguose; validacija, įkėlimo būsenos ir pranešimai teikia grįžtamąjį ryšį.

Kiekvienas savas komponentas yra atskirame faile. Generuotų „shadcn“ sudėtinių komponentų struktūra išlaikyta. Informacijos kortelės, filtrai, šalinimo dialogai, formų pasirinkimai ir podėlio atnaujinimas naudojami pakartotinai.

### 4.1 Viešo būsenos puslapio maketas

Viešas puslapis pateikia skaičius neatskleisdamas serverių adresų ar savininkų. Siaurame ekrane rodiklių kortelės išdėstomos viename stulpelyje.

![Viešo būsenos puslapio maketas](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/public-status.svg)

### 4.2 Serverio ir monitorių maketas

Serverio informacija grupuojama virš monitorių lentelės. Tipo ir būsenos filtrai bei puslapiavimas leidžia pasiekti visus monitorius, taip pat daugiau nei 100 įrašų turintį inventorių.

![Serverio monitorių maketas](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/server-monitors.svg)

### 4.3 Incidento formos maketas

Incidento dialoge grupuojami būsena, pavadinimas, svarbumas ir aprašymas. Įvestys susietos su etiketėmis ir klaidų pranešimais; saugojimo metu pateikimo mygtukas išjungiamas.

![Incidento dialogo maketas](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/incident-dialog.svg)

SVG maketai atvaizduoti ir patikrinti.

### 4.4 Tikrieji sąsajos ekranvaizdžiai

[Visi 24 ekranvaizdžiai](Screenshots-lt-LT) užfiksuoti vietinėje programoje 2026-09-26 naudojant produkcinį sąsajos rinkinį. Jie apima puslapius, formas, informacijos ir šalinimo dialogus bei mobiliąją navigaciją. Sąsajos tekstas anglų kalba.

![Vieša būsena](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/public-status.png)

![Serverio monitoriai](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/server-monitors.png)

![Incidento kūrimas](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/add-incident.png)

![Mobilioji navigacija](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/mobile-navigation.png)

## 5. API ir patikra

API turi 26 programos operacijas, tarp jų – 15 dalykinės srities CRUD ir sąrašų gavimo operacijų. Keliai išlaiko tėvinių ir antrinių objektų apimtį. Sąrašai turi puslapiavimą ir hipermedijos nuorodas, o valdymo suvestinė jungia kelių esybių skaičius. [API apraše](API-Reference-lt-LT) pateiktos nuorodos į sugeneruotas „OpenAPI“ schemas, užklausų pavyzdžius ir atsakymų kodus.

Po paketų pertvarkymo patikrintos visos 26 API operacijos vietiniame API procese: atsakymų kodai atitiko laukiamus, o laikini įrašai buvo pašalinti. Papildomai patikrintos rolės, nuosavybė, validacijos atmetimas be įrašo pakeitimų, antrinių objektų šalinimas, sesijų atšaukimas ir 36 lygiagrečių PATCH užklausų poros. OpenAPI operacijų sutartys išliko tokios pačios, pasikeitė tik schemų paketų vardai. Saugyklos [testavimo instrukcija](https://github.com/Linux123123/uptaris/blob/main/docs/testing.md) aprašo rankinį tikrinimą per „Swagger UI“. Tai nepatvirtina viešo diegimo.

| Reikalavimų grupė | Įrodymai ir rezultatas |
| --- | --- |
| Trys objektai, visas CRUD ir sąrašai, hierarchija | Modeliai, migracijos, hierarchiniai apdorojimo metodai, rankinio tikrinimo instrukcija |
| Puslapiavimas, filtrai, hipermedija, sudėtinis išteklius | Bendros užklausų funkcijos, nuorodos, suvestinė; pridėti monitorių sąsajos filtrai ir puslapiavimas |
| Prasmingi duomenys | Tuščioje bazėje pradinių duomenų komanda sukuria bent po penkis serverius, monitorius ir incidentus |
| Greita API demonstracija ir „OpenAPI“ | Swagger UI, 26 operacijų tikrinimo eiga, sugeneruotos schemos ir pavyzdžiai |
| Registracija, prisijungimas, atsijungimas, JWT, atnaujinimas, rolės ir nuosavybė | Auth paketas; peržiūros metu sesijų, rolių ir nuosavybės patikros sėkmingos |
| Sąsajos CRUD, prisitaikymas, piktogramos, paveikslai, šriftas, animacija, dialogai | Realizuoti komponentai ir stiliai; užfiksuoti ir peržiūrėti kompiuterio bei mobilieji vaizdai |
| Viešas sąsajos ir API talpinimas | Aprašytos diegimo instrukcijos; publikavimas ir viešų adresų patikra dar reikalingi |
| Ataskaita ir trys maketai | Ši ataskaita ir 21 redaguojamas SVG maketas anglų kalba |
| UML diegimo diagrama | Laukiama autoriaus turimos diagramos įterpimo |
| Tikrieji sąsajos ekranvaizdžiai | 24 naršyklės ekranvaizdžiai galerijoje |
| Automatinės patikros iš pradinio aprašo | Aiškiai atsisakyta pagal suderintą rankinę apimtį |

Automatinės patikros apima „TypeScript“, ESLint, formatavimą, produkcinį surinkimą, „Go“ vet, staticcheck ir priklausomybių pažeidžiamumų tikrinimą. Saugykloje nėra „Go“ testų failų, naršyklės testų rinkinio ar „Postman“ rinkinio. API elgsena tikrinama rankiniu būdu pagal testavimo instrukciją. Vienkartinės peržiūros patikros nepakeičia nuolatinio regresinių testų rinkinio.

## 6. Išvados

1. Objektų hierarchija leidžia susieti kiekvieną monitorių ir incidentą su serveriu bei aiškiai apibrėžia API prieigos patikras.
2. Bendri sąsajos ir užklausų komponentai mažina pasikartojantį kodą; monitorių filtrai ir puslapiavimas pašalina ankstesnę 100 įrašų sąsajos ribą.
3. Sesijų tikrinimas ir atnaujinimo žetonų keitimas leidžia išlaikyti prisijungimą bei atšaukti prieigą atsijungus arba administratoriui pakeitus paskyrą.
4. Programa skirta rankiniams operaciniams įrašams. Automatinis pasiekiamumo matavimas neįtrauktas, todėl įrašyta būsena nėra atliktos tinklo patikros įrodymas.
5. Diegimo instrukcijos ir dvikalbė dokumentacija padeda užbaigti perdavimą. Viešas talpinimas ir autoriaus diegimo diagramos įterpimas dar būtini prieš teigiant, kad visa atsiskaitymo medžiaga parengta.

---

[Pradžia](Home-lt-LT) · [Architektūra](Architecture-lt-LT) · [API aprašas](API-Reference-lt-LT) · [English](Project-Report)
