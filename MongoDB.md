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







