# Inleiding tot MongoDB
## Wat is MongoDB?
MongoDB is een NoSQL Database. Dat betekent dat het geen klassieke tabellen gebruikt zoals andere databases. In plaats daarvan slaat MongoDB 
 data op in documenten, die je een beetje kan vergelijken met JSON.

### Een voorbeeld van een MongoDB document.

{
  "naam": "Jente",
  "leeftijd": 22,
  "studie": "Graduaat Programmeren"
}

zoals je kan zien lijkt het een beetje op een javascript object. Dit maakt het net super handig voor moderne webapplicaties.

## Voordelen van een NoSQL Database?

### 1. Een felxibele structuur
Je moet geen vaste tabellen gebruiken, elk document mag andere velden hebben.
### 2. Het is sneller
MongoDB is geoptimaliseerd om veel informatie te schrijven en te lezen op een snel tempo.
### 3. Is handig voor het maken van webapplicaties
Het is perfect te combineren met javascript of Node.js.
### 4. Makkelijk te gebruiken op grote schaal
Je kan met MongoDB gemakkelijk werken op servers.


## Wat zijn praktische toepassingen van MongoDB?
MongoDB wordt vaak gebruikt in situaties waar het belangrijk is om op een grote schaal te kunnen werken, snelheid en flexibiliteit ook belangrijk zijn.

### 1. Webshops
Voor producten dat veel verschillende eigenschappen hebben.

### 2. Mobiele Apps
Voor gebruikersdata, chats,...

### 3. Webapplicaties
Zoals api's, dashboards, real-time dataopslag.

### 4. Content Managemant Systems (zie wiki CMS)
Er zijn verschillende Content management systems die dat gebruik maken van MongoDB voor de backend.


# Installatie van MongoDB met Docker

## Vereisten
Zorg ervoor dat docker op je systeem staat (Zie Docker tutorial wiki)

om te checken of dit is gelukt typ: docker --version in je terminal, dit zou in je terminal moeten verschijnen:

<img width="269" alt="Screenshot 2025-05-28 at 12 13 58" src="https://github.com/user-attachments/assets/f0d4cc33-b6a6-4a3e-9885-0064f0696f29" />

Nu dat dit in orde is gaan we verder met de stappen.

### Stap 1. Mongo container starten.
 Maak een nieuwe map aan.
dit doe je door volgende commando's in je terminal te zetten.

mkdir mongodb-docker
cd mongodb-docker

### Stap 2. Maak een docker compose file aan.

Hier gaan we weer gebruik maken van Visual Studio Code (zie CMS wiki)

en plak het volgende in je visual studio code.


version: '3.1'

services:

  mongo:
    image: mongo
    container_name: mongodb
    restart: always
    ports:
      - 27017:27017
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: Admin123
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:


<img width="440" alt="Screenshot 2025-05-29 at 17 56 43" src="https://github.com/user-attachments/assets/620e4cd4-7141-4777-bab9-e4476da42acb" />


### Stap 3. Start je conatainer.

Om je conatainer te starten voeg je volgend commando in:

docker compose up -d

<img width="569" alt="Screenshot 2025-05-29 at 17 59 40" src="https://github.com/user-attachments/assets/908d3270-d199-45fa-a3cc-b7f7f0700774" />

ga daarna controlleren of hij runt, dit doet u door volgend commando in te geven:

docker ps

<img width="720" alt="Screenshot 2025-05-29 at 18 00 38" src="https://github.com/user-attachments/assets/168ac0fa-0713-4fdc-9cb5-46b3576f101b" />

## Handige Docker commando's voor MongoDB

### Stoppen van de container

in de terminal: docker stop mongodb

<img width="553" alt="Screenshot 2025-05-29 at 22 59 57" src="https://github.com/user-attachments/assets/f2180898-3f1e-40b8-adc0-145db99ec751" />


### (opnieuw) Starten van de container 

in de terminal: docker start mongodb

<img width="559" alt="Screenshot 2025-05-29 at 22 59 34" src="https://github.com/user-attachments/assets/5d85401a-c2d6-4be0-87f5-d3ddd68ace40" />


### Bekijken van de log bestanden

in de terminal: docker logs mongodb

<img width="720" alt="Screenshot 2025-05-29 at 23 02 46" src="https://github.com/user-attachments/assets/3f825813-2850-4ca0-a7d7-6dc5d33dbf97" />

### Interactieve command shell

in de terminal: docker exec -it mongodb mongosh -u admin -p Admin123


<img width="720" alt="Screenshot 2025-05-29 at 23 05 17" src="https://github.com/user-attachments/assets/1ad4e9eb-0021-4d48-8d4a-3a451a03bdd1" />


## Beheer software met behulp van docker

Om MongoDB makkelijker te beheren in een visuele interface, installeren we MongoDB express 

# Beheer van MongoDB

## Basis beheertaken

### Backup maken

in de terminal: docker exec -it mongodb mongodump --username admin --password Admin123 --authenticationDatabase admin --out /data/backup


<img width="720" alt="Screenshot 2025-05-29 at 23 17 07" src="https://github.com/user-attachments/assets/f174ed23-f43b-4dde-b7d8-a0cf4b9d0e49" />

### Schaalbaarheid

MongoDB kan super makkelijk worden geschaald door het verdelen van meerdere servers (sharding) en gebruik te maken van replica sets

## Docker volumes

In de Docker Compose file maakten we al gebruik van 

volumes:
  - mongo-data:/data/db

<img width="198" alt="Screenshot 2025-05-29 at 23 20 15" src="https://github.com/user-attachments/assets/9851d180-9508-4190-9322-19df72712e59" />


Dit voorkomt dat je alles verliest bij het stoppen of verwijderen van je container. Het slaagt je data op buiten de container een dus op je eigen systeem.

### Handige commando's 

in de terminal:

1. docker volume ls  
2. docker volume inspect mongo-data

Wat doet dit?

1. geeft een lijst van volumes
2. geeft info over je volume

<img width="720" alt="Screenshot 2025-05-29 at 23 24 28" src="https://github.com/user-attachments/assets/ca3361cd-e8a1-4189-9e1f-e5c387fdb27c" />


<img width="720" alt="Screenshot 2025-05-29 at 23 25 34" src="https://github.com/user-attachments/assets/a4d99ef0-5db3-46fa-86c9-886e025da16e" />


# Handige links

1. [https://hub.docker.com/_/mongo](https://hub.docker.com/_/mongo)
2. [https://hub.docker.com/_/mongo-express](https://hub.docker.com/_/mongo-express)
3. [https://www.mongodb.com/docs/manual/](https://www.mongodb.com/docs/manual/)
4. [https://www.mongodb.com/resources/products/compatibilities/docker](https://www.mongodb.com/resources/products/compatibilities/docker)