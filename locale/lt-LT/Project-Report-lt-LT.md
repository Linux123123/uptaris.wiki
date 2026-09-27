# Projekto Uptaris ataskaita

**Autorius:** Linas Aleksandravičius, IFF-3/2  
**Modulis:** T120B165 Saityno taikomųjų programų projektavimas, Kauno technologijos universitetas

## 1. Sprendžiamo uždavinio aprašymas

### 1.1. Sistemos paskirtis

Uptaris skirta serverių duomenims, paslaugų patikrų aprašams ir incidentams tvarkyti vienoje vietoje. Operatorius gali pasirinkti serverį, peržiūrėti jo monitorius ir susijusių sutrikimų istoriją. Serverių ir monitorių būsenos atnaujinamos rankiniu būdu.

Trys pagrindiniai objektai sudaro hierarchiją: vienas serveris turi daug monitorių, o vienas monitorius – daug incidentų. Serverio įraše saugomas adresas, operacinė sistema ir būsena. Monitorius aprašo patikros tipą, tikslinį adresą, intervalą ir laukiamą rezultatą. Incidento įraše nurodomas sutrikimas, svarbumas, būsena, pradžios ir išsprendimo laikas.

### 1.2. Funkciniai reikalavimai

| Naudotojas | Galimi veiksmai |
| --- | --- |
| Lankytojas | Peržiūrėti viešą suvestinę, užsiregistruoti ir prisijungti. |
| Stebėtojas | Peržiūrėti savo serverius, monitorius, incidentus ir suvestinę. |
| Operatorius | Kurti, peržiūrėti, redaguoti ir šalinti savo serverius, monitorius bei incidentus. |
| Administratorius | Valdyti visus išteklius, peržiūrėti naudotojus, keisti jų roles ir šalinti paskyras. |

Serverių, monitorių ir incidentų sąrašai filtruojami ir skaidomi į puslapius. Iš objekto peržiūros galima pereiti prie susijusių objektų. Valdymo suvestinėje pateikiamas naudotojui prieinamų serverių, monitorių ir neišspręstų incidentų skaičius.

Registruotas naudotojas gali atsijungti, nustatyti arba pakeisti slaptažodį, susieti arba atsieti Google ir GitHub paskyras, valdyti prieigos raktus, įjungti autentifikavimo programėlės kodus ir gauti atsarginius kodus. Sesija atnaujinama nereikalaujant prisijungti iš naujo. Pašalinus prisijungimo būdą, turi likti bent vienas kitas veikiantis būdas.

## 2. Sistemos architektūra

Numatyta statinę React sąsają talpinti Cloudflare Pages platformoje. SparkedHost VPS serveryje veiks nginx, Go API ir PostgreSQL. Naršyklė naudos HTTPS, o nginx perduos API užklausas Go procesui.

<!-- Čia įterpiama autoriaus jau parengta UML diegimo diagrama. -->

## 3. Naudotojo sąsajos projektas

Toliau pateikti trys SVG maketai ir juos atitinkantys vietinėje programoje užfiksuoti ekranvaizdžiai. Sąsajos tekstai pateikti anglų kalba.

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

Atskirame [api-spec.yaml](https://github.com/Linux123123/uptaris/blob/main/api-spec.yaml) faile API aprašyta OpenAPI 3.1 formatu. Pateiktos užklausų ir atsakymų schemos, autentifikavimo būdai, atsako kodai ir pavyzdžiai.

[API apraše](API-Reference-lt-LT) kiekvienam metodui pateikta užklausa, atsakymas ir galimi atsako kodai. Aprašytos 45 programos operacijos su `/api/v1` prefiksu ir `/healthz` metodas. Prisijungimo pavyzdžiai apima tiek sėkmingą prisijungimą, tiek antrojo veiksnio laukimą. WebAuthn pavyzdžiuose pažymėtos naršyklės pateikiamos reikšmės.

## 5. Išvados

1. Serverio, monitoriaus ir incidento hierarchija susieja sutrikimą su konkrečia paslauga ir serveriu. Naudotojas gali pereiti nuo bendros suvestinės prie reikiamo incidento neieškodamas atskiruose sąrašuose.
2. Rolės ir nuosavybės patikros atskiria peržiūros, priežiūros ir administravimo veiksmus. Operatorius valdo savo įrašus, o administratorius turi prieigą prie visų paskyrų išteklių.
3. Filtruojamos ir puslapiuojamos lentelės bei atskiri veiksmų dialogai leidžia atlikti pagrindines duomenų tvarkymo užduotis. Trys palyginimai parodo, kaip maketai virto veikiančiais langais ir kur realizacija papildyta, pavyzdžiui, puslapio dydžio pasirinkimu.
4. OpenAPI failas ir metodų pavyzdžiai aprašo tą pačią API, kurią naudoja sąsaja. Pagal juos galima parengti kito kliento užklausas ir apdoroti sėkmės atsakymus, įvesties klaidas bei prisijungimo etapus.
5. Uptaris leidžia rankiniu būdu tvarkyti incidentus. Suvestinės remiasi įrašytomis būsenomis, todėl jų naudingumas priklauso nuo to, ar operatoriai atnaujina duomenis pasikeitus paslaugų būsenai.
