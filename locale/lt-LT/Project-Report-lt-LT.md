# Projekto Uptaris ataskaita

**Autorius:** Linas Aleksandravičius, IFF-3/2  
**Modulis:** T120B165 Saityno taikomųjų programų projektavimas, Kauno technologijos universitetas

## 1. Sprendžiamo uždavinio aprašymas

### 1.1. Sistemos paskirtis

Uptaris skirta serverių, paslaugų tikrinimo ir incidentų tvarkymui vienoje vietoje. Operatorius gali pasirinkti serverį, peržiūrėti jo monitorius ir susijusių sutrikimų istoriją. Serverių ir monitorių būsenos atnaujinamos rankiniu būdu.

Trys pagrindiniai objektai sudaro hierarchiją: 
- Vienas serveris turi daug monitorių
- Vienas monitorius – daug incidentų. 

Serverio įraše saugomas adresas, operacinė sistema ir būsena.
Monitorius aprašo patikros tipą, tikslinį adresą, intervalą ir laukiamą rezultatą.
Incidento įraše nurodomas sutrikimas, svarbumas, būsena, pradžios ir pabaigos laikas.

### 1.2. Funkciniai reikalavimai

| Naudotojas | Galimi veiksmai |
| --- | --- |
| Lankytojas | Peržiūrėti viešą suvestinę, užsiregistruoti ir prisijungti. |
| Stebėtojas | Peržiūrėti savo serverius, monitorius, incidentus ir suvestinę. |
| Operatorius | Kurti, peržiūrėti, redaguoti ir šalinti savo serverius, monitorius bei incidentus. |
| Administratorius | Valdyti visus išteklius, peržiūrėti naudotojus, keisti jų roles ir šalinti paskyras. |

Serverių, monitorių ir incidentų sąrašai filtruojami ir pusplapiuojami. Iš objekto peržiūros galima pereiti prie susijusių objektų. Valdymo suvestinėje pateikiamas naudotojui prieinamų serverių, monitorių ir neišspręstų incidentų skaičius.

Registruotas naudotojas gali atsijungti, nustatyti arba pakeisti slaptažodį, susieti arba atsieti Google ir GitHub paskyras, valdyti prieigos raktus, įjungti antro faktoriaus autentifikaciją ir gauti atsarginius kodus. Sesija atnaujinama nereikalaujant prisijungti iš naujo.

## 2. Sistemos architektūra

Statinė React sąsają talpinama Cloudflare Pages platformoje. 
SparkedHost VPS serveryje veikia nginx, Go API ir PostgreSQL.

![2 Diegimo Diagrama](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/diagrams/deployment.jpg)

## 3. Naudotojo sąsajos projektas

Toliau pateikti trys SVG maketai ir juos atitinkantys įgyvendintos UI atitikmenys.

### 3.1. Serverių sąrašas

Būsenų filtrai, serverių lentelė ir pridėjimo mygtukas išliko numatytose vietose. Realizacijoje papildomai galima pasirinkti, kiek eilučių rodyti viename puslapyje.

**Maketas**

![3.1. Serverių sąrašas — maketas](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/servers.svg)

**Realizacija**

![3.1. Serverių sąrašas — realizacija](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-servers.png)

### 3.2. Serverio monitoriai

Serverio duomenys pateikiami virš monitorių lentelės. Realizacijoje tipo ir būsenos filtrai perkelti į lentelės antraštę, šalia pridėjimo mygtuko.

**Maketas**

![3.2. Serverio monitoriai — maketas](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/server-monitors.svg)

**Realizacija**

![3.2. Serverio monitoriai — realizacija](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-server-monitors.png)

### 3.3. Incidento kūrimas

Dialoge išlaikyta numatyta laukų seka: būsena, pavadinimas, svarbumas ir aprašymas. Saugojimo ir uždarymo mygtukai pateikti po forma.

**Maketas**

![3.3. Incidento kūrimas — maketas](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/incident-dialog.svg)

**Realizacija**

![3.3. Incidento kūrimas — realizacija](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-add-incident.png)

## 4. API specifikacija

Atskirame [doc.json](https://uptaris-api.linux123123.com/swagger/doc.json) faile API aprašyta OpenAPI 3.1 formatu. Pateiktos užklausų ir atsakymų schemos, autentifikavimo būdai, atsako kodai ir pavyzdžiai.

Yra implementuota [Swagger UI](https://uptaris-api.linux123123.com/swagger) testuoti užklausas.

[API apraše](API-Reference-lt-LT) kiekvienam metodui pateikta užklausa, atsakymas ir galimi atsako kodai. Aprašytos visos 45 programos operacijos. Prisijungimo pavyzdžiai apima tiek sėkmingą prisijungimą, tiek antrojo veiksnio laukimą. WebAuthn pavyzdžiuose pažymėtos naršyklės pateikiamos reikšmės.

## 5. Išvados

1. Naudojant REST API buvo atskirta sistemos serverio ir kliento dalis, todėl React aplikacija liko nepriklausoma nuo backend realizacijos, o tas pats API gali būti naudojamas ir kitų klientų ar integracijų.

2. Go leido sukurti paprastą serverio aplikaciją, kuri lengvai kompiliuojama ir diegiama, o statinis tipizavimas sumažino dalį klaidų, kurios kitu atveju būtų pastebėtos tik vykdymo metu.

3. Gin suteikė tik pagrindinius HTTP maršrutizavimo ir middleware mechanizmus, todėl projekte neatsirado daug nereikalingos karkaso abstrakcijos, tačiau aplikacijos sluoksnių, validacijos ir klaidų apdorojimo struktūrą reikėjo sukurti savarankiškai.

4. React komponentų modelis leido greitai kurti ir pakartotinai naudoti vartotojo sąsajos elementus, todėl atskiri puslapiai ir funkcijos nereikalavo dubliuoti kodo.

5. TanStack Router, Query, Form ir Table padengė beveik visas pagrindines frontendo duomenų valdymo, maršrutizavimo, formų ir lentelių problemas, o išsami dokumentacija ženkliai sumažino laiką, reikalingą šių funkcijų realizavimui.

6. shadcn komponentai pagreitino vartotojo sąsajos kūrimą ir suteikė gerą bazinę komponentų struktūrą, tačiau jų pradinės temos ir komponentų dizainas išlieka lengvai atpažįstamas kaip shadcn ir sunkiai išsiskiria iš kitų panašiai sukurtų sistemų.

7. JWT leido paprastai realizuoti autentifikuotas API užklausas be serverio pusėje saugomos kiekvienos prieigos žetono būsenos, tačiau vien JWT nesuteikia gero būdo iš karto panaikinti jau išduoto žetono galiojimą.

8. Duomenų bazėje saugomos autentifikacijos sesijos padėjos ištaisyti JWT trūkumus, nes atsijungus ar panaikinus sesiją galima uždrausti toliau naudoti su ja susietus žetonus ir valdyti prisijungimus atskirai.

9. PostgreSQL reliacinis modelis gerai atitinka Uptaris duomenų struktūrą, nes vartotojai, serveriai, monitoriai, incidentai ir autentifikacijos sesijos turi aiškius tarpusavio ryšius, kuriuos galima kontroliuoti pačios duomenų bazės apribojimais.

10. Statinį React frontendą galima diegti nepriklausomai nuo Go API, todėl Cloudflare Pages leidžia atsisakyti atskiro serverio statiniams failams, automatizuoti diegimą ir laikyti frontendo infrastruktūrą paprastesnę.

11. Atskiras frontend ir backend diegimas suteikia daugiau lankstumo, tačiau kartu atsiranda papildomos CORS, slapukų, domenų ir autentifikacijos konfigūracijos, kurių nebūtų monolitinėje aplikacijoje.

12. Aiškus API maršrutų, handlerių, middleware, autentifikacijos ir duomenų sluoksnių atskyrimas sumažino tarpusavio priklausomybes ir padarė backend kodą lengviau plečiamą bei prižiūrimą.

13. Didžiausia projekto sudėtingumo dalis buvo ne CRUD operacijos, o autentifikacija, autorizacija, sesijų valdymas, validacija, saugumo apribojimai ir korektiškas HTTP klaidų apdorojimas, todėl šioms dalims reikėjo skirti daugiau dėmesio nei pagrindinei logikai.
