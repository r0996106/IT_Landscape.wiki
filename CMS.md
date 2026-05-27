# CMS ( Content Management System )

## 1) Inleiding tot WordPress

Voor dit project heb ik gekozen om met WordPress te werken. WordPress is één van de populairste CMS-systemen, het is flexibel in gebruik en je zit niet vast aan één partij. Je kunt altijd switchen van hostingprovider. Je kunt altijd switchen van thema. En je kunt makkelijk plugins installeren, activeren en deactiveren.

## 2) Belangrijke concepten?

WordPress Gutenberg maakt gebruik van een op blokken gebaseerd ontwerpsysteem, waardoor het veel gebruiksvriendelijker is voor gebruikers van alle niveaus. 

Door de functies en ontwerpmogelijkheden te begrijpen, kunt u uw ideale website creëren zonder te hoeven programmeren.

WordPress maakt gebruik van de programmeertaal PHP. Alle content wordt opgeslagen in een MySQL-database, en standard HTML/CSS aan de front-end.


## 3) Opstarten instructies

### Projectmap aanmaken

**a) Bij het projectmap aanmaken, je kiest eerst een folder waar je de project wilt aanmaken, daarna open je een terminal in die folder om de project aanmaken.**

---

<img width="600" height="450" alt="12" src="https://github.com/user-attachments/assets/afd5844a-3778-438d-a4f9-4bf665167e8e" />

---

**b) Hier voert u deze command erin, om de project aanmaken.**

Command: 

```
**mkdir cms-project**
```
* mkdir = “make directory” (map aanmaken)
* wordpress-docker = de naam van de nieuwe map
---


<img width="900" height="350" alt="1" src="https://github.com/user-attachments/assets/7b5a6451-5a4c-4d95-9f69-e940ff328d37" />

---

**c) De command:**

```
**New-Item docker-composer.yml** 
```
---

Maakt een nieuw bestand aan met de naam docker-composer.yml in de huidige folder.

In PowerShell wordt New-Item gebruikt om nieuwe bestanden of folders aanmaken.

<img width="900" height="350" alt="2" src="https://github.com/user-attachments/assets/16b5a389-d470-425a-92a4-0f3bd28c746e" />

---

**d) Je voert deze code in het aangemaakte bestand in:**

* Deze docker-compose.yml bestand maakt automatisch een WordPress website met een MySQL database aan in Docker containers.
* De database service slaat alle WordPress gegevens op, en de WordPress service draait de website op poort 8090.
* De containers starten automatisch opnieuw op en de database gegevens blijven opgeslagen via een Docker volume.


```
version: '3.8'

services:
  db:
    image: mysql:8.0
    container_name: wordpress_db
    restart: always
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always
    ports:
      - "8090:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    depends_on:
      - db

volumes:
  db_data:
```

---


**e) Om deze containers starten gebruik je:**

```
docker compose up -d
```
<img width="600" height="300" alt="4" src="https://github.com/user-attachments/assets/1812a062-79d6-4ab4-a6e2-17f6f04106f6" />


---

Om te stoppen:

```
docker compose down
```
---


**f) Website openen:**

Je opent je browser en gaat naar:

```
http://localhost:8090/
```
---

**g) Als u de website opent, krijgt u een formulier te zien.**

* U vult uw gegevens in om te kunnen inloggen.
* Nadat u alles hebt ingevuld, klikt u op **WordPress installeren**.

<img width="600" height="700" alt="5" src="https://github.com/user-attachments/assets/f5b00183-4f1b-49aa-842f-493d28878e13" />

---

**h) Daarna wordt u doorgestuurd naar de inlogpagina. Daar vult u uw gegevens in om toegang te krijgen tot de website.**

<img width="400" height="500" alt="6" src="https://github.com/user-attachments/assets/53f09307-d526-445b-b6af-0665e41a6767" />

---

**i) Als u bent ingelogd, krijgt u de website te zien.**


<img width="600" height="300" alt="7" src="https://github.com/user-attachments/assets/e8bb49ca-96cb-40f5-b451-5afd332b0c10" />

---


**j) Links van de website ziet u een menu. Daar klikt u op Pagina’s.**

Op de pagina Pagina’s ziet u bovenaan een knop "Pagina toevoegen". U klikt erop en u wordt naar een lege pagina gestuurd.

---

<img width="950" height="350" alt="9" src="https://github.com/user-attachments/assets/8ab37124-3711-4584-8272-64b8562809f8" />

<img width="950" height="350" alt="10" src="https://github.com/user-attachments/assets/8e86d639-650f-4082-8ce4-e82375f273d4" />

---

## 4) CV-pagina aanmaken:

* Nadat je op Pagina toevoegen hebt geklikt, zie je een lege pagina.

* Links boven zie je een blauw plusje.

---

* Je klikt op dat blauwe plusje, je ziet links een lijst blokken, en dan bij de zoekbalk zoek je op Groep.
```
Groep: verzamelt blokken in een container
```
* Je maakt een Groep met 1 groote gedeelte, daar voeg je 2 kolommen: één derde en twee derde verdeling.

---


<img width="1000" height="500" alt="a" src="https://github.com/user-attachments/assets/8e005e27-acfa-43e5-bcbe-7dadcdd4f559" />

---

**Mijn twee kolommen zien er zo uit. Links bij Lijstweergave zie je welke blokken ik allemaal heb gebruikt.**

---

<img width="650" height="300" alt="6" src="https://github.com/user-attachments/assets/a5b27955-11b4-4fa2-ad6b-3e71fd49fdee" />
<img width="650" height="300" alt="7" src="https://github.com/user-attachments/assets/43f83bb1-611c-431f-8630-3d8e78e3d60b" />

---

## 5) Het eindresultaat:

---

<img width="758" height="572" alt="11" src="https://github.com/user-attachments/assets/e6d7f314-dc45-4f59-be50-e6bb143586cc" />

---
