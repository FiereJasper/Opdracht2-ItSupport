# Microservices Opdracht 2

## Containerized IT-supportoplossing

De bedoeling van dit project is om een IT-supportsysteem op te zetten dat eenvoudig gestart en gestopt kan worden, zonder dat er gegevens verloren gaan.

Ik maak gebruik van een ticketingsysteem en een Knowledge Base die hun gegevens opslaan in een MariaDB-database. Daarnaast gebruik ik Uptime Kuma om te controleren of alle services beschikbaar blijven. Wanneer een service uitvalt, verstuurt Uptime Kuma een e-mailmelding.

Het volledige systeem wordt opgezet met Docker, waarbij Docker Compose gebruikt wordt om de verschillende containers gezamenlijk te beheren.


## Gebruikte technologieën

- **Docker** – Wordt gebruikt om de verschillende applicaties in afzonderlijke containers te draaien.
- **Docker Compose** – Wordt gebruikt om de verschillende containers te configureren, op te starten en samen te laten werken.
- **MariaDB** – De database waarin de gegevens van het ticketingsysteem en de Knowledge Base worden opgeslagen.
- **GLPI** – Het ticketingsysteem waarmee IT-supportaanvragen beheerd en opgevolgd kunnen worden.
- **BookStack** – De Knowledge Base waarin documentatie en informatie bijgehouden kunnen worden.
- **Uptime Kuma** – Wordt gebruikt om de beschikbaarheid van de verschillende services te monitoren.


## Projectstructuur

### Gebruikte containers

| Container | Docker-image | Functie |
|---|---|---|
| Database | `mariadb:13.1.2-ubi10` | Beheert de databases van GLPI en BookStack. |
| Knowledge Base | `linuxserver/bookstack:version-v26.12` | Beheert de Knowledge Base. |
| Ticketing | `glpi/glpi:12.0.3` | Beheert het ticketingsysteem. |
| Statuspagina | `louislam/uptime-kuma:2` | Monitort de beschikbaarheid van de services. |

### Docker-volumes

| Volume | Functie |
|---|---|
| `db_files` | Slaat de databases van GLPI en BookStack op. |
| `glpi_files` | Slaat de bestanden van GLPI op. |
| `bookstack_files` | Slaat de configuratiebestanden van BookStack op. |
| `uptime_kuma_data` | Slaat de configuratie en de SQLite-database van Uptime Kuma op. |

### Communicatie tussen de containers

GLPI en BookStack maken verbinding met de MariaDB-container om hun gegevens op te slaan en op te halen.

Uptime Kuma monitort de beschikbaarheid van GLPI en BookStack via het interne Docker-netwerk.

Door gebruik te maken van Docker-volumes blijven de gegevens bewaard wanneer containers worden gestopt, verwijderd of opnieuw aangemaakt.


## Netwerk en gebruikte poorten

| Service | Poort | Doel |
|---|---|---|
| GLPI | 8080 | Ticketingsysteem |
| BookStack | 6875 | Wiki / Knowledge Base |
| Uptime Kuma | 3001 | Statuspagina |
| MariaDB | 3306 (intern) | Database |

MariaDB is enkel bereikbaar binnen het interne Docker-netwerk. 
Poort 3306 wordt niet gepubliceerd naar de hostmachine of het externe netwerk.

De andere services zijn bereikbaar via de volgende adressen:

- GLPI: `http://localhost:8080`
- BookStack: `http://localhost:6875`
- Uptime Kuma: `http://localhost:3001`

Je kan `localhost` ook veranderen door een intern ip adres.



## Installatie en configuratie

Volg onderstaande stappen om het project lokaal te installeren en op te starten.

### 1. Clone de repository

Voer het volgende commando uit om de repository te downloaden:

```bash
git clone https://github.com/FiereJasper/Opdracht2-ItSupport.git
```

### 2. Ga naar de projectmap

```bash
cd Opdracht2-ItSupport
```

### 3. Maak het `.env`-bestand aan

Kopieer het voorbeeldbestand naar een nieuw `.env`-bestand:

```bash
cp .env.example .env
```

### 4. Configureer de omgevingsvariabelen

Open het `.env`-bestand en vul de nodige variabelen in.

Pas onder andere de volgende gegevens aan:
- MariaDB root-wachtwoord.
- Databasegebruikers en wachtwoorden voor GLPI en BookStack.
- BookStack APP_URL.
- BookStack APP_KEY.

Gebruik veilige wachtwoorden en deel het `.env`-bestand nooit publiekelijk.

### 5. Start de containers

Voer het volgende commando uit om alle containers op te bouwen en op de achtergrond te starten:

```bash
sudo docker compose up -d --build
```

### 6. Controleer de status

Controleer of alle containers correct draaien:

```bash
sudo docker compose ps
```


## Databaseconfiguratie

### Keuze voor MariaDB

Ik heb gekozen voor MariaDB om twee redenen:

1. MariaDB is open-source en daardoor gratis te gebruiken.
2. Tijdens de lessen hebben we met MariaDB gewerkt, waardoor ik al over de nodige kennis beschik om deze database te configureren en te beheren.

### Databases en gebruikers

Binnen MariaDB worden twee afzonderlijke databases aangemaakt:
- **GLPI:** database voor het ticketingsysteem.
- **BookStack:** database voor de Knowledge Base.

Voor beide toepassingen wordt een afzonderlijke databasegebruiker aangemaakt. Elke gebruiker krijgt enkel de nodige rechten op zijn eigen database. Hierdoor hebben de toepassingen geen toegang tot elkaars database.

### Database-initialisatie

Via de standaard omgevingsvariabelen van de MariaDB-container kan één database en bijbehorende gebruiker automatisch aangemaakt worden.

Om ook de BookStack-database en bijbehorende gebruiker aan te maken, heb ik een eigen initialisatiescript geschreven:

`./database/init/init-databases.sh`

Dit shellscript wordt via de Dockerfile gekopieerd naar:

`/docker-entrypoint-initdb.d/`

MariaDB voert de scripts in deze map uit wanneer de database voor het eerst wordt geïnitialiseerd met een lege datadir.

Het initialisatiescript maakt de BookStack-database en de bijbehorende databasegebruiker aan en kent de nodige rechten toe.

De initialisatiescripts worden niet opnieuw uitgevoerd bij een gewone herstart van de container. De bestaande databasegegevens blijven bewaard via het Docker-volume `db_files`.


