# CMS ( Content Management System )

## 1) Inleiding tot WordPress

Voor dit project heb ik gekozen om met WordPress te werken. WordPress is één van de populairste CMS-systemen, het is flexibel in gebruik en je zit niet vast aan één partij. Je kunt altijd switchen van hostingprovider. Je kunt altijd switchen van thema. En je kunt makkelijk plugins installeren, activeren en deactiveren.

## 2) Belangrijke concepten?

WordPress Gutenberg maakt gebruik van een op blokken gebaseerd ontwerpsysteem, waardoor het veel gebruiksvriendelijker is voor gebruikers van alle niveaus. 

Door de functies en ontwerpmogelijkheden te begrijpen, kunt u uw ideale website creëren zonder te hoeven programmeren.

WordPress maakt gebruik van de programmeertaal PHP. Alle content wordt opgeslagen in een MySQL-database, en standard HTML/CSS aan de front-end.


## Opstarten instructies

### Projectmap aanmaken

a) Bij het projectmap aanmaken, je kiest eerst een folder waar je de project wilt aanmaken, daarna open je een terminal in die folder om de project aanmaken.

<img width="600" height="450" alt="12" src="https://github.com/user-attachments/assets/afd5844a-3778-438d-a4f9-4bf665167e8e" />

b) Hier voert u deze command erin, om de project aanmaken.

Command: 

**mkdir wordpress-docker**

<img width="900" height="350" alt="1" src="https://github.com/user-attachments/assets/7b5a6451-5a4c-4d95-9f69-e940ff328d37" />

c) De command:

**New-Item docker-composer.yml** 

Maakt een nieuw bestand aan met de naam docker-composer.yml in de huidige folder.

In PowerShell wordt New-Item gebruikt om nieuwe bestanden of folders aanmaken.

<img width="900" height="350" alt="2" src="https://github.com/user-attachments/assets/16b5a389-d470-425a-92a4-0f3bd28c746e" />


d) U voert deze code in dat gemaakt file:

* Deze docker-compose.yml bestand maakt automatisch een WordPress website met een MySQL database aan in Docker containers.
* De database service slaat alle WordPress gegevens op, en de WordPress service draait de website op poort 8090.
* De containers starten automatisch opnieuw op en de database gegevens blijven opgeslagen via een Docker volume.



