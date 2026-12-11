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


