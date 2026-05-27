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

## Projectmap aanmaken:
```
mkdir mongodb-docker
```

<img width="1477" height="535" alt="1" src="https://github.com/user-attachments/assets/fb22090f-1d86-4e61-9758-f5e1e8037dde" />

## Een file aanmaken:
```
New-Item docker-compose.yml
```

<img width="1473" height="563" alt="2" src="https://github.com/user-attachments/assets/4038cf35-69c5-4b82-bac6-1e03e5e11fb8" />

## De configuratie van MongoDB:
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

## MongoDB container opstarten:
```
docker compose up -d
```

<img width="1472" height="328" alt="4" src="https://github.com/user-attachments/assets/80496217-3174-4bd4-b986-6f96a38407be" />


# 3) Beheer

---

