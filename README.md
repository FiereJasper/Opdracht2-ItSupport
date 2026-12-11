# Microservices Opdracht 2

## Containerized IT-supportoplossing

De bedoeling van dit project is om een IT-supportsysteem op te zetten dat eenvoudig gestart en gestopt kan worden, zonder dat er gegevens verloren gaan.

Ik maak gebruik van een ticketingsysteem en een Knowledge Base die hun gegevens opslaan in een MariaDB-database. Daarnaast gebruik ik Uptime Kuma om te controleren of alle services beschikbaar blijven. Wanneer een service uitvalt, verstuurt Uptime Kuma een e-mailmelding.

Het volledige systeem wordt opgezet met Docker, waarbij Docker Compose gebruikt wordt om de verschillende containers gezamenlijk te beheren.



