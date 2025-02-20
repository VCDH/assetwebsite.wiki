# Bulk assets toevoegen/updaten

Er bestaat een mogelijkheid om assets in bulk in te lezen. Deze functionaliteit is echter nog onvoldoende uitontwikkeld om beschikbaar te kunnen stellen aan eindgebruikers. Een bulk import kan wel op verzoek worden uitgevoerd. Op deze pagina is beschreven wat hiervoor nodig is.

## Aparte import per type asset

De assetwebsite ondersteunt verschillende typen assets (CAM, DRIP, PRIS, TDI, TWI, VRI). Per type asset moet een apart bestand worden aangeleverd. Het is niet mogelijk om meerdere typen assets bij elkaar in één bestand te importeren.

## Bestandsformaat

De te importeren assets moeten in een tabel in CSV-formaat worden aangeleverd. De tabel moet op regel 1 unieke kolomkoppen hebben. Dat wil zeggen dat iedere kolom een naam moet hebben op regel 1 en dat er niet twee kolommen met dezelfde naam zijn. Het is handig als de kolomnamen exact overeen komen met de veldnamen zoals ze gebruikt worden door de assetwebsite. Bekijk op de assetwebsite de details van een willekeurig asset van hetzelfde type om de veldnamen te zien.

## Verplichte velden

De volgende velden zijn verplicht voor alle typen assets:
* code
* naam
* latitude 
* longitude
* heading  
* status
* aansturing
* wegbeheerder
* onderhoud
* voeding
* verbinding

Afhankelijk van het type asset zijn er de volgende aanvullende verplichte velden:
* DRIP:
    * type
* CAM:
    * PTZ
* VRI en TDI:
    * iVRI

De waarde van sommige velden is beperkt tot een vaste keuzelijst. De waarde in de CSV-tabel moet dan exact overeen komen met de schrijfwijze uit de keuzelijst (inclusief hoofdletters/kleine letters en spaties). Geadviseerd wordt om de juiste waarden op te zoeken in het venster waarin handmatig een asset toegevoegd kan worden. Dit kan vrij worden bekeken zonder daadwerkelijk iets op te slaan.

Standaardtekst en bewegwijzering voor DRIPs kan niet worden geïmporteerd.

## Coördinaten

De ervaring leert dat Excel nogal goed is in het verhaspelen van WGS84 coördinaten. Controleer na het opslaan of de coördinaten met een punt als decimaalscheidingsteken en zonder duizendtallenscheidingstekens zijn opgeslagen. Advies is om de cel in te stellen op tekst in plaats van getal.

## Bijwerken van bestaande assets

Wanneer het wenselijk is om bestaande assets bij te werken, dan dient het veld code exact overeen te komen met de code van bestaande assets. Bij enig verschil in schrijfwijze wordt een nieuwe asset aangemaakt in plaats van de bestaande bij te werken. Geadviseerd wordt om de downloadfunctie op de pagina Tabel te gebruiken om zeker te zijn van de juiste codes.