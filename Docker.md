# Wat is Docker?

Docker is een open source platform waarmee je applicaties in containers verpakt. Zo’n container kun je daarna deployen naar eender welke omgeving "on premise servers of in de cloud" en meteen draaien.

Op één server kun je meerdere Docker-containers runnen, elk met z’n eigen applicatie. Die containers zijn volledig van elkaar geïsoleerd, wat zorgt voor betere security en betrouwbaarheid.

# Waarom gebruik je Docker?
Met Docker zorg je ervoor dat applicaties consistent presteren, door containers te gebruiken, optimaliseer je het gebruik van hardware.

Je kunt containers eenvoudig op meerdere servers of cloudomgevingen presenteren.

Docker images maken het mogelijk om gemakkelijk verschillende versies van je applicatie te beheren.

# Geschidenis van Docker:

Docker werd voor het eerst ontwikkeld in 2013 door Solomon Hykes binnen een PaaS (Platform-as-a-Service) bedrijf genaamd dotCloud. Eigenlijk heeft dotCloud een grote innovatie gestart door dit systeem, dat het gebruikte voor eigen infrastructuur, open te stellen.

# Huidige toepassingen
* Microservices: applicaties opsplitsen in kleine, onafhankelijke services.
* CI/CD: automatiseren van builds, tests en deployments.
* Cloud native apps: applicatie die specifiek gebouwd zijn voor de cloud.
* Dev/test omgevingen: consistente omgevingen voor development en testing.
* Schaalbare systemen: containers dynamisch op en afschalen afhankelijk van load.

# Installatie van Docker Desktop:

## Stap 1 - Applicatie downloaden
Ga naar https://www.docker.com/products/docker-desktop/ en klik op "Download Docker Desktop".

<img width="500" height="300" alt="1" src="https://github.com/user-attachments/assets/2766c684-d5e4-48b9-963e-06634e224a28" />

## Stap 2 - Installatie configureren
Op configuratiescherm, hier zie je 'als je snelkoppeling op het bureaublad wilt. Laat dit aangevinkt staan en klik op "OK".

Wanneer de installatie gedaan is, klik je op "Close".

<img width="500" height="300" alt="2" src="https://github.com/user-attachments/assets/76c4c3f3-f78b-4031-bd37-ce8613d8e717" />
<img width="500" height="300" alt="3" src="https://github.com/user-attachments/assets/09a3f853-5c32-4c0a-89fe-12e2bb1cfcf2" />



## Stap 3 - Aanmelden
Na het opstarten vraagt Docker Desktop om aan te melden. Je kunt inloggen met een Google-account, Github of een Docker-account.

<img width="500" height="300" alt="4" src="https://github.com/user-attachments/assets/ee3be91a-1c0e-467e-b2db-9180bfba4850" />
<img width="500" height="300" alt="5" src="https://github.com/user-attachments/assets/632b7800-cefc-4be4-a945-0da1612136da" />


## Stap 4 - Docker app is klaar
Je ziet nu het hoofdscherm van Docker Desktop.

<img width="500" height="300" alt="6" src="https://github.com/user-attachments/assets/caef26c4-6a41-4b37-9208-97227de28387" />


# Basiscommando's

Hieronder staan de belangrijikste Docker commando's om containers en images te beheren via terminal.
1) **docker build -t getting-started:** met dit commando werd het Dockerfile gebruikt om een ​​nieuwe containerimage te bouwen.


<img width="600" height="300" alt="image-build" src="https://github.com/user-attachments/assets/a167affa-7782-46d6-ab39-90a0d04b927d" />


2) **docker run -dp 3000:3000 getting-started:** dit start de container op specifieke image naam.


<img width="600" height="300" alt="docker-run" src="https://github.com/user-attachments/assets/abb0e00a-cd33-4c59-9de2-8dbe7431d3e1" />


3) **docker ps:** Toont de actieve containers.


<img width="600" height="300" alt="container-tonen" src="https://github.com/user-attachments/assets/c1ca5492-acd6-4be4-a16b-437883057b48" />


4) **docker stop fd36cd30faaf:** Gebruik dit commando om de container te stoppen.


<img width="600" height="300" alt="container-stoppen" src="https://github.com/user-attachments/assets/cabf58d4-88e5-4ae0-89dc-e4236c5e863a" />


5) **docker rm:** zodra de container gestopt is, u kunt de conatiner verwijderen.

<img width="600" height="300" alt="container-verwijderen" src="https://github.com/user-attachments/assets/8fd97d04-5575-47ee-be82-12456a4ac309" />
