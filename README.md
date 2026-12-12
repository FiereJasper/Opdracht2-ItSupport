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


#### BookStack APP_KEY genereren

BookStack vereist een unieke APP_KEY om bepaalde gegevens veilig te versleutelen.

Genereer deze sleutel met het volgende commando:

```bash
openssl rand -base64 32
```

Voeg `base64:` toe aan het begin van de gegenereerde sleutel en vul deze in bij `BOOKSTACK_APP_KEY` in het `.env`-bestand.

Bijvoorbeeld:

```dotenv
BOOKSTACK_APP_KEY=base64:GENERATED_KEY
```

Gebruik een eigen gegenereerde sleutel en deel deze niet publiekelijk.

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


## Beschrijving en handleiding van de services

### GLPI – Ticketingsysteem

GLPI is een applicatie waarmee verschillende IT-helpdeskfuncties uitgevoerd kunnen worden. Je kunt bijvoorbeeld een inventaris bijhouden van laptops, servers, netwerkapparaten en andere IT-apparatuur.

Daarnaast biedt GLPI verschillende IT-assistentiefuncties, zoals:
- Tickets beheren en opvolgen.
- IT-services beheren.
- Statistieken raadplegen.
- Licenties en budgetten beheren.
- Een Knowledge Base bijhouden.

In deze opstelling maken we gebruik van de ticketingfunctionaliteit.

#### Hoe beheer je tickets?

Ga in je browser naar:

`http://IP-ADRES:8080`

Vervang `IP-ADRES` door het IP-adres van de machine waarop Docker draait.

Bij de eerste aanmelding kun je gebruikmaken van de standaardinloggegevens van GLPI:

- **Gebruikersnaam:** `glpi`
- **Wachtwoord:** `glpi`

Ik raad aan om een eigen administratoraccount aan te maken en het standaardaccount vervolgens uit te schakelen of het wachtwoord ervan te wijzigen.

Dit kan via **Administration → Users**. Om het standaardaccount aan te passen, selecteer je de gebruiker `glpi`. Hiervoor kan gevraagd worden om opnieuw je huidige wachtwoord in te voeren.

Om tickets te beheren of aan te maken, ga je in de linkerzijbalk naar **Assistance → Tickets**.

Hier krijg je een overzicht van de bestaande tickets. Om een nieuw ticket aan te maken, klik je op de gele knop **Add** in de bovenbalk.

### BookStack – Knowledge Base

Zoals eerder vermeld, is BookStack een Wiki / Knowledge Base. Hiermee kun je documentatiepagina's aanmaken en informatie over verschillende onderwerpen structureren.

De structuur van BookStack bestaat uit drie belangrijke onderdelen:

- **Shelves:** een soort boekenplank waarop je meerdere Books over hetzelfde onderwerp kunt verzamelen.
- **Books:** bevatten hoofdstukken en pagina's over een bepaald onderwerp.
- **Pages:** de eigenlijke documentatiepagina's waarin je informatie schrijft.

#### Hoe beheer je Books?

Ga in je browser naar:

`http://IP-ADRES:6875`

Vervang `IP-ADRES` door het IP-adres van de machine waarop Docker draait.

Bij de eerste aanmelding kun je gebruikmaken van de standaardinloggegevens van BookStack:

- **E-mailadres:** `admin@admin.com`
- **Wachtwoord:** `password`

Ik raad aan om dit account onmiddellijk aan te passen met je eigen e-mailadres en een veilig wachtwoord.

Ga hiervoor naar **Settings → Users**.

Hier kun je een nieuwe gebruiker aanmaken via **Add New User** of een bestaande gebruiker aanpassen. Wanneer je een gebruiker selecteert, kun je onder andere de naam, het e-mailadres, het wachtwoord en de gebruikersrechten wijzigen.

#### Hoe maak je een Book aan?

Je kunt op twee manieren beginnen:

**Optie 1: Eerst een Shelf aanmaken**

Rechtsboven → Shelves → Create one now.

**Optie 2: Rechtstreeks een Book aanmaken**

Rechtsboven → Books → Create one now.

Een Shelf kun je vergelijken met een boekenplank waarop je meerdere Books over hetzelfde onderwerp verzamelt.

### Uptime Kuma – Monitoring en statuspagina

Uptime Kuma is een applicatie waarmee je de beschikbaarheid van verschillende services kunt monitoren.

#### Hoe maak je een monitor aan?

Ga in je browser naar:

`http://IP-ADRES:3001`

Vervang `IP-ADRES` door het IP-adres van de machine waarop Docker draait.

Bij de eerste aanmelding moet je zelf een administratoraccount aanmaken. Dit account gebruik je om Uptime Kuma te beheren.

Om een monitor aan te maken, klik je rechtsboven op **Add New Monitor**.

In deze opstelling gebruiken we de volgende instellingen:

| Instelling | Waarde | Uitleg |
|---|---|---|
| Monitor Type | HTTP(s) | Controleert of een webservice bereikbaar is. |
| Friendly Name | BookStack | Naam waarmee je de monitor herkent. |
| URL | `http://wiki` | Intern adres van de BookStack-container. |
| Heartbeat Interval | 60 | Om de hoeveel seconden Uptime Kuma de service controleert. |
| Retries | 3 | Hoeveel mislukte pogingen er maximaal gebeuren voordat de monitor de service als onbereikbaar beschouwt. |

De overige instellingen kunnen op hun standaardwaarden blijven staan.

**Opmerking:** Omdat Uptime Kuma zich in hetzelfde Docker-netwerk bevindt als BookStack, GLPI en MariaDB, kunnen we de servicenaam uit `docker-compose.yml` gebruiken in plaats van het IP-adres.

Voorbeelden:
- `http://wiki` voor BookStack.
- `http://ticket` voor GLPI.
- `database` voor MariaDB (voor een eventuele TCP-monitor op poort 3306).

#### Hoe stel je e-mailmeldingen in?

In deze opstelling gebruik ik een e-mailadres van One.com om meldingen te versturen.

Ga naar **Settings → Notifications → Set up notifications**.

Kies vervolgens de volgende instellingen:

| Instelling | Waarde |
|---|---|
| Notification Type | Email (SMTP) |
| Friendly Name | My Email Alert (1) |
| Hostname | `send.one.com` |
| Port | 587 |
| Security | STARTTLS |
| Username | Je volledige e-mailadres |
| Password | Je mailboxwachtwoord |
| From Email | Het e-mailadres waarmee je de meldingen verstuurt. |
| To Email | Het e-mailadres waarop je de meldingen wilt ontvangen. |

De Friendly Name mag je zelf kiezen. Deze naam gebruik je later om de notificatie aan een monitor te koppelen.

Klik op **Test** om te controleren of Uptime Kuma verbinding kan maken met de SMTP-server en de e-mail correct kan versturen.

Om de notificatie aan een bestaande monitor te koppelen:

1. Open de gewenste monitor.
2. Klik op **Edit**.
3. Selecteer de aangemaakte notificatie, bijvoorbeeld `My Email Alert (1)`.
4. Sla de wijzigingen op.

Vanaf dat moment ontvang je e-mailmeldingen wanneer de gemonitorde service uitvalt of opnieuw beschikbaar wordt.


## Beheer en onderhoud

Docker Compose maakt het eenvoudig om de verschillende containers te beheren.

### Containers starten

Om alle containers op de achtergrond te starten:

```bash
sudo docker compose up -d
```

### Containers stoppen

Om alle containers te stoppen en te verwijderen, zonder de opgeslagen volumes te verwijderen:

```bash
sudo docker compose down
```

### Status controleren

Om te controleren welke containers actief zijn:

```bash
sudo docker compose ps
```

### Logs bekijken

Om de logs van een specifieke container te bekijken:

```bash
sudo docker compose logs [service]
```

Vervang `[service]` door de naam van de gewenste service, bijvoorbeeld `wiki`, `ticket` of `database`.

### Containers opnieuw opbouwen

Wanneer er wijzigingen zijn aangebracht aan bijvoorbeeld de Dockerfile, kunnen de containers opnieuw opgebouwd worden met:

```bash
sudo docker compose up -d --build
```

### Docker-volumes

Docker-volumes bewaren de opgeslagen gegevens wanneer containers worden gestopt of verwijderd. Hierdoor blijven onder andere de databases, configuratiebestanden en monitoringgegevens behouden.

