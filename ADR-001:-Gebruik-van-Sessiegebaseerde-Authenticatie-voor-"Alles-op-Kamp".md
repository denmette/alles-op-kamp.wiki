#### Status
Aangenomen

#### Context
"Alles op Kamp" is een applicatie ontwikkeld met Vaadin en Spring Boot, bedoeld om barbeheer en administratie voor jeugdkampen te faciliteren. De applicatie vereist een betrouwbare en interactieve gebruikerservaring, met mogelijk toekomstige uitbreidingen voor andere administratieve functies. Het is belangrijk dat de authenticatiebenadering de interactie tussen client en server ondersteunt, beveiliging waarborgt en een solide gebruikerservaring biedt.

#### Besluit
We hebben besloten om een **sessiegebaseerde authenticatie** aanpak te gebruiken voor de applicatie. Deze beslissing is gebaseerd op de volgende overwegingen:
- **Gebruikerservaring**: Vaadin ondersteunt out-of-the-box sessiebeheer dat goed integreert met rijke, interactieve UI-componenten, wat essentieel is voor onze applicatie.
- **Eenvoud**: Sessiegebaseerd beheer is relatief eenvoudig te implementeren met Vaadin en Spring Boot, waardoor we snel kunnen ontwikkelen en onderhouden.
- **Schaalbaarheid**: Hoewel sessiegebaseerde oplossingen enige uitdagingen kunnen bieden bij het schalen, zijn onze huidige vereisten en gebruikersaantallen beheersbaar binnen deze benadering.
- **Veiligheid**: Met de juiste configuraties en beveiligingspraktijken kan een sessiegebaseerd systeem veilig worden gemaakt tegen veelvoorkomende beveiligingsrisico's.

#### Gevolgen
Door deze beslissing zullen we gebruik maken van de standaard sessiemanagement en beveiligingsmogelijkheden van Spring Security, geconfigureerd voor een sessiegebaseerde context. Dit houdt in:
- Inzetten van HTTP-sessies om gebruikersstatus over requests heen bij te houden.
- Implementeren van Spring Security configuraties die zijn afgestemd op sessiebeveiliging, inclusief CSRF-beveiliging en sessie-fixatie bescherming.
- Het opzetten van server-side sessieopslag, wat impliceert dat we moeten zorgen voor voldoende servercapaciteit en geheugenmanagement om de sessies te beheren.

We zullen ook regelmatig onze benadering en de implicaties ervan herzien om te verzekeren dat het systeem blijft voldoen aan de beveiligingseisen en schaalbaarheid als de gebruikersaantallen groeien of als de applicatievereisten veranderen.

#### Datum van Besluit
2024-04-24