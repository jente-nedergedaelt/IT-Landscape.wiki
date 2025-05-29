# CI/CD
Continuous Integration / Continuous Deployment


## Wat is CI/CD
CI/CD (Continuous Integration / Continuous Deployment) zorgt ervoor dat alle teams in staat zijn om software vaker te releasen zonder alles in te moeten zetten op kwaliteit of manuele tussenkomst. Elke keer wanneer dat jij of iemand anders iets aanpast in de code start de pipeline automatisch. Een pipeline is een reeks van stappen (of taken) die automatisch worden uitgevoerd na een wijziging in de code.

### Voorbeeldje

Je doet een git push -> dan start de pipeline automatisch

wat gebeurt er in de pipeline:
1. Het test de code
2. Het bouwt een docker image
3. Het zet het online (bv op github of een server)

## Het biedt verschillende voordelen:
1. Minder risico's: makkelijk om fouten op te sporen en te corrigeren.
2. Sneller herstel bij incidenten: bij problemen kan er gemakkelijk worden terug gekeerd naar een vorige stabiele versie.
3. Betere samenwerking: door directe feedback en het makkelijk delen van code.
4. Efficientie: Door handmatige stappen te minimaliseren en dus moeite bespaart voor ontwikkelaars.

# Mijn docker image pushen naar Github

## Kies een App

Ik heb gebruik gemaakt van de [Docker tutorial app](https://docs.docker.com/get-started/workshop/02_our_app/)

## Code naar github

### mijn repository:

[https://github.com/jente-nedergedaelt/getting-started-app](https://github.com/jente-nedergedaelt/getting-started-app)


<img width="720" alt="Screenshot 2025-05-30 at 00 37 18" src="https://github.com/user-attachments/assets/1945e293-d883-434b-b06c-ca0262d6fb47" />


### Docker file toevoegen

<img width="324" alt="Screenshot 2025-05-30 at 00 41 15" src="https://github.com/user-attachments/assets/e29d12cb-6316-491a-8217-ddd792df2609" />


### Github Action configureren

voeg dit toe in je docker compose file in de zelf aangemaakte map .github/workflows

name: Docker CI/CD Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
    - name: Repo clonen
      uses: actions/checkout@v3

    - name: Inloggen bij GitHub Container Registry
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Docker image bouwen en pushen
      uses: docker/build-push-action@v5
      with:
        context: .
        push: true
        tags: ghcr.io/${{ github.repository_owner }}/voorbeeldapp:latest

<img width="720" alt="Screenshot 2025-05-30 at 00 49 48" src="https://github.com/user-attachments/assets/1ec727b1-2159-44b8-8652-4b118eb7a27e" />


### Resultaat

kijk na of bij elke push automatisch een nieuwe image wordt gebouwd.
kijk na of de image op github te staan komt.

[Link naar image](https://github.com/jente-nedergedaelt/getting-started-app/pkgs/container/voorbeeldapp)

[andere link](ghcr.io/jente-nedergedaelt/voorbeeldapp:latest)

<img width="720" alt="Screenshot 2025-05-30 at 01 08 54" src="https://github.com/user-attachments/assets/70f37f39-6bef-4922-999b-75f0624ca2ea" />

### Testen

Verander een klein stukje tekst in de code van de app en doe erna een commit naar de branch.

Kijk na of de action automatisch wordt gestart.
Kijk na of er een nieuwe image is verschenen.

<img width="720" alt="Screenshot 2025-05-30 at 01 25 14" src="https://github.com/user-attachments/assets/ab963dc8-904a-4bab-b89c-20a1eb96600f" />



# Handige links

[https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images](https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images)

[https://docs.docker.com/get-started/workshop/02_our_app/](https://docs.docker.com/get-started/workshop/02_our_app/)