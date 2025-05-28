## 1. Wat is Docker?
Docker wordt gebruikt om programma's of applicaties te verpakken, zodat je ze overal op dezelfde manier kunt runnen. Onze leerkracht vergeleek het een beetje met een soort doos waar je alles kan inzetten wat een app nodig heeft. 

### 1.2 klein voorbeeld:
Stel je voor dat je zelf een app hebt gemaakt dat goed werkt op je eigen laptop, maar op een andere computer loopt alles fout door de verschillende instellingen en verschillende versies van de software die je hebt gebruikt. Docker lost dit probleem op door alles wat je app nodig heeft in 1 file (doos) te steken. Een soort "container", die op elk systeem en elke computer/lapotp werkt.



## 2. Waarom gebruiken we Docker?
1. Geen gezeur van "bij mij werkt het wel": alles werkt op dezelfde manier, overal.
2. Het is makkelijk om te testen: je kan snel iets uittesten of naar productie brengen.
3. Je kan het makkelijk opnieuw opstarten: Containers starten snel op en kunnen makkelijk verwijdert worden.



### 3. Heel kort gezegd
Docker maakt je leven als developer gewoon een pak gemakkelijker.

## 
## 
## 4. Historische content en huidige toepassingen van Docker

### 4.2 Hoe is Docker ontstaan?
Vroeger werd er vaak gebruik gemaakt van Virtuele Machines (VM's) om apps in aparte omgevingen te runnen. Dat werkte wel, maar het was vaak zwaar om op te starten, traag en namen heel veel geheugen in beslag. Daarvoor had je dus heel krachtige servers nodig.

In 2013 werd Docker gelanceerd. Het werd geintroduceerd als een lichter alternatief. Het idee was om iets te maken dat wel een aparte omgeving bood, maar zonder al die extra opslag en zware virtuele machine. Zo kwamen ze met containers: een soort van mini omgeving dat niet veel middelen gebruikt en een kleine opslag nodig heeft.


### 4.3 Waar wordt Docker vandaag de dag voor gebruikt?
Docker wordt in de IT wereld vandaag de dag bijna overal gebruikt:

1. Webontwikkeling: je kan je back-end, front-end en database elk apart runnen in een aparte container.
2. Het testen: bij het testen van je app draait die in exact dezelfde omgeving als iedereen, dus je zal minder verrast worden door fouten.
3. CI/CD: Docker heeft een grote rol bij automatische build en deploy cases.
4. Cloud: Grotere apps worden opgesplitst in verschillende containers.

### 4.4 Fun fact
Zelf grote bedrijven als: Google, Spotify en Netflix maken allemaal gebruik van Docker.

## 5. Instalatie gids Macbook Sillicon
### Stap 1. Ga naar de officiele Docker website

surf naar: https://www.docker.com/products/docker-desktop/

<img width="720" alt="Screenshot 2025-05-28 at 11 54 23" src="https://github.com/user-attachments/assets/7eced194-440b-40fa-ac5e-a7a4d13d620b" />

Klik op de knop "Download for mac - Apple Silicon"


### Stap 2. Voer de installer uit

2.1 Dubbelklik op het bestand dat je net hebt gedownload. (Docker.dmg)

 
<img width="316" alt="Screenshot 2025-05-28 at 11 59 15" src="https://github.com/user-attachments/assets/3543bb63-2713-497c-bca9-ce11c0a06ff3" />


2.2 Sleep Docker in de Applicatie folder

 
<img width="717" alt="Screenshot 2025-05-28 at 12 01 19" src="https://github.com/user-attachments/assets/6f4cb117-d725-45b9-bbe9-5d994ad5e748" />

### Stap 3. Open Docker Desktop

<img width="720" alt="Screenshot 2025-05-28 at 12 10 23" src="https://github.com/user-attachments/assets/26e57a25-16f5-446b-87fa-cda578626bc3" />

### Stap 4. Test of Docker werkt via Terminal
4.1 Open terminal en typ het commando: "docker --version"

 
<img width="565" alt="Screenshot 2025-05-28 at 12 13 34" src="https://github.com/user-attachments/assets/b244d83e-991c-4417-97d0-a1ff8c7d86d3" />

4.2 als alles goed verlopen is zou men volgende moeten krijgen in de Terminal:

 
<img width="269" alt="Screenshot 2025-05-28 at 12 13 58" src="https://github.com/user-attachments/assets/f0d4cc33-b6a6-4a3e-9885-0064f0696f29" />

### Klaar voor gebruik
Je kan nu beginnen aan het bouwen van containers!


## 6. Basis Commando's

### 1. docker --version
controleer of je docker correct hebt geinstalleerd of kijk of je up to date bent.

<img width="565" alt="Screenshot 2025-05-28 at 12 13 34" src="https://github.com/user-attachments/assets/b244d83e-991c-4417-97d0-a1ff8c7d86d3" />


### 2. docker pull
download een image van docker (de app store van docker)


bv. docker pull drupal


<img width="562" alt="Screenshot 2025-05-28 at 16 40 00" src="https://github.com/user-attachments/assets/d307f492-4bf8-4de7-adb8-c587d5150a1c" />


Haalt de officiele drupal image op.

### 3. docker run "docker file id"
start je container

### 4. docker ps

docker ps

<img width="568" alt="Screenshot 2025-05-28 at 16 53 30" src="https://github.com/user-attachments/assets/91b2f2c4-aab3-4a2b-8719-c222cf1fe6d5" />


toont alle containers die draaien

(door -a toe te voegen zie je alle containers)

### 5. docker stop

docker stop "dockerfile naam of ID"

<img width="562" alt="Screenshot 2025-05-28 at 16 56 46" src="https://github.com/user-attachments/assets/92fc0e4d-ae48-44c3-8611-ee5e205cb53b" />


stopt de container

### 6. docker rm

docker rm "container naam"

<img width="479" alt="Screenshot 2025-05-28 at 17 12 51" src="https://github.com/user-attachments/assets/0864d725-9ad4-4dde-9944-5dc4b02bc7fc" />

verwijdert de container

### 7. docker images

<img width="525" alt="Screenshot 2025-05-28 at 17 07 30" src="https://github.com/user-attachments/assets/d2d694ac-3abb-4413-89f7-a7f7a02ec35d" />

toont alle images

### 8. docker rmi

docker rmi hello-world

<img width="565" alt="Screenshot 2025-05-28 at 17 18 45" src="https://github.com/user-attachments/assets/06fb612e-6fde-4057-a9a3-15eaf57fcdc9" />

verwijdert de hello-world image

### 9. docker built

docker built -t (naam) .

<img width="567" alt="Screenshot 2025-05-28 at 17 21 27" src="https://github.com/user-attachments/assets/f058666b-313a-45f6-a945-04c0ff973276" />

-t zorgt ervoor dat je het een naam kan geven (tag)
. geeft het pad van de build



## 7. Dockerfile
### Wat is een Dockerfile
Een Dockerfile is gewoon een tekstbestand waarin je stap voor stap schrijft hoe een Docker container moet worden opgebouwd.
Je kan het een beetje vergelijken met een reccept voor je App: je zet erin welk besturingssysteem je nodig hebt, welke bestanden het moet kopieren, welke commando's het moet uitvoeren en  welke container Docker moet opstarten.

### 7.1 Voorbeeldje van Dockerfile
1. FROM node:18  
2. COPY . /app  
3. WORKDIR /app  
4. RUN npm install  
5. CMD ["npm", "start"]

uitleg:

1. We gebruiken Node.js.
2. We kopieren de code naar de container.
3. We zetten de werkmap in /app.
4. We installeren de packages.
5. We starten de app.

### 8. Kort besluit
Een dockerfile legt eigenlijk vast hoe je container gebouwd moet worden, zodat je telkens eenzelfde omgeving hebt om je app in te runnen.


## 9. Docker Compose

### 9.1 Wat is een Docker Compose file en waarvoor wordt het gebruikt?
Docker Compose is een tool waarmee je meerdere containers tegelijk kunt starten/gebruiken en beheren, met 1 enkel bestand. In plaats van 1 voor 1 containers te moeten starten via de terminal, kan je met Docker Compose al de containers in 1 keer starten.

### 9.2 Waarom gerbuiken we Docker Compose?
Wanneer je een website zou maken met een fron-end, back-end en een database zou je 3 verschillende containers nodig hebben. Deze zou je allemaal handmatig moeten starten via de terminal, maar dit kan al snel lastig worden en kan ook zorgen voor fouten. Docker Compose neemt deze zorgen allemaal weg!

### 9.3 Hoe werkt Docker Compose?
Je maakt een DOcker Compose bestand aan. In dit bestand beschrijf je welke containers je wilt gebruiken, welke images deze nodig hebben, welke poorten je opent, enzovoort. 

### 9.4 Voorbeeldje van een Docker Compose file
version: '3.8'

1. services:
2.  backend:
     build: ./backend
    ports:
      - "3000:3000"
3.   depends_on:
      - database

4. database:
    image: mongo
    ports:
      - "27017:27017"
5.   volumes:
      - db-data:/data/db

uitleg:

1. Services: hier worden de containers gedefinieert.
2. Backend: de map ./backend bevat een Dockerfile. Deze wordt gebruikt door Docker Compose om de backend container te maken.
3. Depends_on: zorgt ervoor dat de backend pas start wanneer de database klaar is.
4. Database: we gebruiken de MongoDB image.
5. Volumes: Hier bewaar je de data van MongoDB, zodat deze niet verloren gaat.


### 10. Kort besluit
Docker Compose is 1 bestand dat meerdere containers tegelijkertijd start. Het is handig voor projecten met een front-end, back-end, database. Het kan je heel wat tijd en fouten besparen en het is super populair voor development en testing.

