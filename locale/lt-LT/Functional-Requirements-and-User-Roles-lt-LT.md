# Funkciniai reikalavimai ir naudotojų rolės

## Sistemos paskirtis

Projekto tikslas – sukurti sistemą, skirtą serverių ir juose veikiančių paslaugų būsenos bei pasiekiamumo stebėjimui.

Sistemą sudaro internetinė aplikacija ir REST API. Operatoriai prideda serverius, aprašo jų HTTP, TCP ar ICMP monitorius ir rankiniu būdu keičia būsenas bei registruoja incidentus. Automatinės tinklo patikros ir automatinis incidentų išsprendimas neįtraukti į suderintą apimtį. Tai pradiniame projekto apraše numatytų automatinių patikrų išimtis.

Pagrindiniai sistemos taikomosios srities objektai:

- **Serveris** – stebimas serveris.
- **Monitorius** – serveriui priskirta pasiekiamumo patikra.
- **Incidentas** – monitoriaus užregistruotas sutrikimas.

Objektai tarpusavyje susieti ryšiais: vienas serveris gali turėti daug monitorių, o vienas monitorius – daug incidentų.

## Funkciniai reikalavimai

### Neregistruotas naudotojas

- Peržiūrėti viešą sistemos būsenos puslapį.
- Užsiregistruoti.
- Prisijungti prie sistemos.

### Registruotas naudotojas

- Atsijungti nuo sistemos.
- Peržiūrėti prieinamus serverius.
- Peržiūrėti serverių monitorius.
- Peržiūrėti monitorių incidentus.
- Filtruoti ir puslapiuoti serverių, monitorių bei incidentų sąrašus.
- Peržiūrėti pagrindinį puslapį su apibendrinta serverių, monitorių ir incidentų informacija.

### Operatorius

- Atlikti visas naudotojui prieinamas operacijas.
- Pridėti, redaguoti ir šalinti serverius.
- Kurti, redaguoti ir šalinti serverių monitorius.
- Kurti, redaguoti ir šalinti monitorių incidentus.

### Administratorius

- Atlikti visas operatoriui prieinamas operacijas.
- Peržiūrėti sistemos naudotojus.
- Valdyti visų naudotojų serverius, monitorius ir incidentus.
- Šalinti sistemos naudotojus.

---

[Pradžia](https://github.com/Linux123123/uptaris/wiki/Home-lt-LT) · [Reikalavimai ir rolės](https://github.com/Linux123123/uptaris/wiki/Functional-Requirements-and-User-Roles-lt-LT) · [![en-US](https://flagcdn.com/24x18/us.png) English](https://github.com/Linux123123/uptaris/wiki/Functional-Requirements-and-User-Roles) · [Kodo saugykla](https://github.com/Linux123123/uptaris)
