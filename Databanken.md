# 1) Inleiding tot MongoDB

## Wat is een MongoDB?
is een NoSQL database, er is geen schema, de documenten worden in de vorm van JSON opgeslagen en de structuur van deze documenten is flexibel.


## Voordelen van een NoSQL database:

* geen vaste structuur nodig
* makkelijk uit te breiden
* werkt goed met grote hoeveelheden data
* snelle ontwikkeling van applicaties
* geschikt voor flexibele data die vaak verandert

---

## Praktische toepassingen van MongoDB:

### Webapplicaties

MongoDB wordt gebruikt om data op te slaan van websites en apps zoals:

* gebruikersaccounts
* berichten
* reacties
* profielen

---

### API back-ends

MongoDB wordt vaak gebruikt in API’s om data op te slaan en op te halen.

Het werkt goed omdat data snel aangepast kan worden zonder vaste structuur.

---

### Content Management Systemen

MongoDB kan gebruikt worden om content op te slaan zoals:

* teksten
* afbeeldingen
* pagina’s

---


# 2) Installatie

## **Instructies voor het starten van een MongoDB container met docker**

## 1) Projectmap aanmaken:
```
mkdir mongodb-docker
```

<img width="1477" height="535" alt="1" src="https://github.com/user-attachments/assets/fb22090f-1d86-4e61-9758-f5e1e8037dde" />

## 2) Een file aanmaken:
```
New-Item docker-compose.yml
```

<img width="1473" height="563" alt="2" src="https://github.com/user-attachments/assets/4038cf35-69c5-4b82-bac6-1e03e5e11fb8" />

## 3) De configuratie van MongoDB:
```
version: '3.8'

services:
  mongo:
    image: mongo:latest
    container_name: mongodb
    restart: always
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

<img width="1118" height="577" alt="3" src="https://github.com/user-attachments/assets/47d005b4-e460-491d-a1ca-1b617624876c" />

## 4) MongoDB container opstarten:
```
docker compose up -d
```
**Als alle stappen zijn uitgevoerd, betekent dat jouw MongoDB container nu is opgestart.**

<img width="1472" height="328" alt="4" src="https://github.com/user-attachments/assets/80496217-3174-4bd4-b986-6f96a38407be" />


# Docker commando's voor het beheren van een MongoDB container:

## 1) Lijst van containers bekijken:

```
Docker ps
```

<img width="1476" height="491" alt="5" src="https://github.com/user-attachments/assets/1a4c01e8-f541-4cd9-9f57-1ba033a4a493" />


## 2) Logs bekijken: is belangrijk om te controleren of alles werkt zoals:

* Zijn er errors.
* Start de container correct.
* Is MongoDB bereikbaar.

```
docker logs mongodb
```

<img width="1465" height="743" alt="6" src="https://github.com/user-attachments/assets/435af3c0-1bd4-4b0e-9fb4-d5babb45ee54" />

## 3) Container starten en stoppen

Starten:
```
docker compose up -d
```
betekenis: **-d** is start alles en laat mijn terminal met rust

Stoppen:
```
docker compose down
```

# Mongo Express toevoegen aan Docker Compose

## 1) Je opent docker-compose.yml, en je voegt extra code toe naast MongoDB:

```
mongo-express:
    image: mongo-express
    container_name: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_SERVER: mongo
      ME_CONFIG_BASICAUTH_USERNAME: admin
      ME_CONFIG_BASICAUTH_PASSWORD: admin123 
```

**Jou hele code ziet er zo uit:**

<img width="1046" height="686" alt="7" src="https://github.com/user-attachments/assets/e24f9807-4a96-4b81-861a-5cdf9b72b443" />


## 2) Container terug opstarten:

---

```
docker compose up -d
```

**Nu starten 2 containers tegelijk:**

* MongoDB
* Mongo Express

<img width="1458" height="208" alt="8" src="https://github.com/user-attachments/assets/e61d623a-270e-458c-8dfb-33ff72350b51" />


Ga naar: 

```
http://localhost:8081
```

Ziet u login pagina:

Je geeft u gebruiksnaam en wachtwoord erin:
* Gebruiksnaam: admin
* Wachtwoord: admin123

<img width="700" height="350" alt="9" src="https://github.com/user-attachments/assets/4019b828-57b7-4a15-818a-254ea2a9be35" />

### Je zou nu minstens moeten zien:

* Mongo Express UI
* databases lijst

---

<img width="800" height="400" alt="10" src="https://github.com/user-attachments/assets/515e161a-5dce-4c5f-96ac-d78572dd6226" />


Nieuwe database aanmaken:

```
docker exec -it mongodb mongosh
```

Deze code opent de MongoDB shell binnen je Docker container.

<img width="800" height="300" alt="11" src="https://github.com/user-attachments/assets/09faef65-236b-4dca-88a7-1b48f1210b1c" />


Dan:

```
use school
```
**Dit kiest of maakt een database**

```
db.students.insertOne({ name: "Ali", age: 20 })
```
**Dit voegt één document toe aan de collection**


<img width="697" height="241" alt="12" src="https://github.com/user-attachments/assets/f3e74277-fbcf-4f81-b3f0-eec7cf9c39a8" />

```
db.students.find()
```
**Dit toont alle documenten in collection**

<img width="862" height="46" alt="13" src="https://github.com/user-attachments/assets/c6ed6819-3295-493d-a911-8ac3fd94b78e" />

---

## 3) Resultaat

Op localhost zie je in de database dat er een student is toegevoegd.

<img width="1462" height="621" alt="14" src="https://github.com/user-attachments/assets/c4eb67fa-cc74-4e7f-aa0a-6db42b07a7fe" />


# 3) Beheer

## Uitleg basisbeheer:

**Bij het beheren van MongoDB database, zijn er belangrijke taken zoals back-ups maken, gegevens herstellen, monitoring, schaalbaarheid en persistente opslag.**

---

### Back-up maken: 

is belangrijk voor het gegevensverlies te voorkomen bij crashes of fouten.

```
docker exec mongodb mongodump --out /data/backup
```
<img width="1463" height="137" alt="15" src="https://github.com/user-attachments/assets/1bac28c9-d582-49d8-800c-09220deddf3f" />


### Monitoring en controle

Een beheerder moet controleren of MongoDB correct werkt.

Containers bekijken:

```
docker ps
```

Logs bekijken:

```
docker logs mongodb
```
**Hiermee kun je foutmeldingen of statusinformatie bekijken.**



Verbinding testen:

```
docker exec -it mongodb mongosh
```

**Opent de MongoDB-shell binnen de container.**

Daarna kun je bijvoorbeeld uitvoeren:

```
show dbs
```

**Om alle databases te tonen.**


### Schaalbaarheid van MongoDB:

De voordeel van MongoDB is de eenvoudige schaalbaarheid.

**MongoDB heeft:**

**1) Vertical scaling:**
* Meer RAM of CPU toevoegen aan de server

**2) Horizontal scaling:**
* Data verdelen over meerdere servers via sharding

MongoDB kan grote hoeveelheden data verwerken doordat gegevens verspreid worden opgeslagen.


## Gebruik van docker volumes voor persistente opslag:

Containers zijn standaard tijdelijk. Zonder volumes verdwijnen de gegevens wanneer een container verwijderd wordt.

### MongoDB-container starten met volume:

```
volumes:
  - mongo_data:/data/db
```

Je voegt dit toe aan u docker-compose.yml bestand.

```
version: '3.8'

services:
  mongo:
    image: mongo:latest
    container_name: mongodb
    restart: always
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

  mongo-express:
    image: mongo-express
    container_name: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_SERVER: mongo
      ME_CONFIG_BASICAUTH_USERNAME: admin
      ME_CONFIG_BASICAUTH_PASSWORD: admin123  

volumes:
  mongo_data:
```

Controle van het volume kan gebeuren met:
```
docker volume ls
```

<img width="1228" height="321" alt="16" src="https://github.com/user-attachments/assets/f05bb790-14ea-43e9-826c-3ce4284c4b7b" />

