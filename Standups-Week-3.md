# Ma 02-11-20
## Doel
Vandaag wilde ik zo ver mogelijk komen met het ophalen van de data uit de RDW datasets en deze opschonen/in de juiste vorm zetten die ik wil. Dit zal een behoorlijke opgave worden, en ik verwacht dat dit niet gelijk goed zal gaan.

## Gedaan/Problemen
Ik ben de dag begonnen met het college in de ochtend. Tijdens dit college heb ik nagedacht over wat ik met D3 zou willen maken. Momenteel lijkt het mij leuk om een bubble plot te gaan maken, waarbij je als interactiviteit de assen kan bepalen. Ik wil dus meerdere assen beschikbaar maken die de gebruiker kan selecteren.

Ik ben de hele dag bezig geweest met proberen de data die ik binnen kreeg te filteren, zodat er in de objecten alleen de entry's staan die ik wil gebruiken zoals bijvoorbeeld `areaid` en `capacity`. Het filteren hierin is me nog niet gelukt. Ik wil namelijk wel een array met objecten behouden zoals de data is zodra je hem van de API binnen krijgt. Alleen met de entry's die ik nuttig vind. Ik heb nu wel de tip gekregen van Vincent om wellicht met `Object.entry` te werken, dus hier zal ik morgen verder mee gaan.

## Geleerd
- Object.entry is wellicht handig om te gebruiken
- Ik wil een interactieve bubbleplot gaan maken
- `Promise.all` gebruiken om meerdere datasets in een keer te kunnen binnenhalen

<br>

# Di 03-11-20
## Doel
Vandaag wilde ik zo ver mogelijk komen met het ophalen van de data uit de RDW datasets en deze opschonen/in de juiste vorm zetten die ik wil. Ik wil er voor zorgen dat beide datasets helemaal gefilterd worden zodat alleen de entry's over blijven die ik wil gebruiken. Dan kan ik morgen aan de slag gaan met het samenvoegen van de 2 datasets.

## Gedaan/Problemen
Ik ben vandaag dus de hele dag bezig geweest met het opschonen van de data. Het is gelukt om de datasets in te laden en een er van is ook getransformeerd naar alleen zinvolle entries. Ik begrijp ook beter hoe de `.then` correct gebruikt kan worden en deze zo kort mogelijk te noteren. Ook begrijp ik hoe `Promise.all` gebruikt moet worden. 

Ik moet er nu voor gaan zorgen dat de opschoon functie meerdere argumenten accepteert, zodat ik beide datasets in een keer in die functie kan gebruiken. En de stap daarna is om de opgeschoonde datasets samen te voegen zodat ik slechts een object heb met alle nuttige informatie er in. Ook zie ik dat ik de comments in zowel Engels als Nederlands schrijf, dus dat zal ik even moeten aanpassen.

## Geleerd
- `Promise.all` begrijpen en deze gebruiken wanneer het nodig is
- `.then()` netjes te chainen
- Functional programming beter toe te passen met hulp van Jonah en Vincent

# Wo 04-11-20
## Doel
Vandaag wilde ik mijn concept uitwerken in schetsen en er voor zorgen dat de datasets gecombineerd en gestructureerd zijn.

## Gedaan/Problemen
Vandaag ben ik compleet vast komen te zitten. Ik ben begonnen met het bedenken hoe ik mijn concept wilde visualiseren, en kwam er achter dat ik externe data nodig heb die de inwoners van steden en wellicht ook de gemiddelde leeftijd er van weergeeft. Ik ben lang bezig geweest met deze data zoeken en heb veel geprobeerd om met de StatLine API te communiceren. Deze API geeft echter apart gestructureerde data waarbij je meerdere fetches moet doen. Vervolgens kwam ik er achter dat de externe data niet via een API hoeft te komen.

Ik kon dus de data van CBS gaan gebruiken. Totdat ik er op gewezen werd dat deze data niet over steden gaat, maar over gemeentes en de data van RDW gaat over steden. Momenteel loop ik dus vast op mijn concept omdat ik de data die ik er voor nodig heb niet kan vinden. Verder heb ik vandaag ook niet verder kunnen werken met mijn code waardoor ik daar op achter loop, en met d3 en mijn schetsen loop ik ook nog achter. Stres begint dus zeker toe te nemen aangezien ik vast loop met mijn concept en achter kom te lopen.

## Geleerd
- De data voor mijn concept is momenteel incompleet en lastig te vinden en druk neem toe

# Do 05-11-20
## Doel
Ik had als doel vandaag om een concept te kunnen presenteren de Volkskrant en vooral om niet meer in de knoop te zitten met de data die ik niet kan vinden.

## Gedaan/Problemen
In de ochtend ben ik aan de gang gegaan met schetsen om een concept te kunnen laten zien aan de volkskrant. Met de feedback van de Volkskrant hoop ik vervolgens verder te kunnen gaan met het concept. Ik heb vandaag verder gecodeerd en het is gelukt om alle data samen te voegen in een object, zodat ik alleen de nuttige data nog over heb, en dit allemaal op een plaat heb. Tijdens het samenvoegen ben ik er echter achter gekomen dat er slechts 13 parkeerplaatsen tussen de datasets overeenkomen die rolstoel toegankelijk zijn. Dit is te weinig voor een visualisatie, ik zal dus met de geo-data punten aan de slag moeten gaan en deze naar de Google API moeten sturen om de stad terug te krijgen.
 
Feedback Volkskrant:
1. Zet een stap terug: Kijk naar de interessante punten in de data die je hebt. Kijk naar vergelijking steden, parkeeraanbieders etc.
2. Data zoals inwoners en leeftijd is niet nodig, houd het simpel.
3. Het is wellicht beter om meerdere simpele visualisaties te maken die een goed verhaal vertellen dan een ingewikkelde.

Ik vond dit fijne feedback waar ik het ook wel mee eens was. Deze feedback help ook met verder gaan, aangezien ik geen data nodig heb van inwoners en leeftijd. Het enige is dat ik om inzichten in de data te kunnen krijgen eerst de locatie moet weten van de parkeerplaatsen. Ik zal dus eerst de geolocaties moeten filteren met JS om dit inzicht te kunnen krijgen. Dit zal dus morgen moeten gebeuren. Ook wil ik morgen gaan beginnen met D3. 

## Geleerd
- Objecten mergen met behulp van `...<object>`
- Data moet ik opnieuw bekijken voor interessante inzichten
- Ik moet de Google Maps API gaan gebruiken om stadsnamen te vinden

<br>

# Vr 06-11-20
## Doel
De geo locaties (lng, lat) uit de nieuwe RDW dataset filteren. Ik zal deze geo locaties daarna toe moeten voegen/moeten mergen met de objecten die ik al heb. Vervolgens moet ik een API vinden om geolocaties naar te sturen en een stadsnaam terug krijgen. 

## Gedaan/Problemen
Het is gelukt om een functie te schrijven die geo locaties filtert uit de dataset en deze data vervolgens te mergen met de data die ik al had staan. Ik zal nu een API moeten vinden die ik kan gebruiken om de data uit te krijgen. De `Google Maps API` gaat hem niet worden aangezien ik creditcard gegevens in moet voeren om een account aan te maken, maar ik heb geen creditcard.

## Geleerd
- nieuwe waardes aan een object toe voegen door door een object te mappen en bij elke entry: `entry.keyName = variabel` te doen

