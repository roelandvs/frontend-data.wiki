# Gedaan in weekend:  

In het weekend heb ik een API gevonden waar ik het me lukt om een correcte fetch te doen en data terug te krijgen. (OpenCage Geocoding API)
Dit is [hier](https://github.com/roelandvs/frontend-data/wiki/OpenCage-Geocoding-API) te vinden op een aparte pagina.

# Ma 09-11-20
## Doel
Vandaag wil ik er voor zorgen dat ik met de API van alle 1003 parkeerplaatsen de plaatsnaam weet. Deze data zal ik dus een keer ophalen, en vervolgens opslaan in een apart JSON bestand en lokaal inladen zodat ik niet elke keer 1003 request zal moeten doen naar de API. 

## Gedaan/Problemen
Het is gelukt om alle data op te halen uit de API en deze op te slaan in een JSON bestand. Dit heb ik gedaan door het alle data die ik ontving in een array te pushen en dit te loggen naar de console. Dit duurde meer dan 35 min omdat ik om de 2 seconde een fetch deed.

In Chrome kan je `console.save(array/object, "bestandsnaam.json")` te doen en dit genereert een json bestand van wat je logt. Hiervoor moet je eerst een [Snippet](https://coderwall.com/p/prhwzg/add-console-save-to-chrome) aanmaken in je Chrome met code die er voor zorgt dat je een JSON bestand uit de console.save krijgt. 

## Geleerd
- Een dynamische url creëren die elke keer een nieuwe fetch naar de API doet.
- Ik heb geleerd dat ik met npm package [parcel](https://parceljs.org/getting_started.html) npm packages kan gebruiken in combinatie met JS in de browser en ook in modules kan werken. 
- Ik heb geleerd om een JS object om te zetten in een JSON bestand met `console.save(____, ____)` in combinatie met een [Chrome Snippet](https://coderwall.com/p/prhwzg/add-console-save-to-chrome) waardoor ik alle gefetchde data van de API om kon zetten in een JSON bestand en deze lokaal in te laden.

<br>

# Di 10-11-20
## Doel
De twee datasets te mergen op basis van de long/lat gegevens en vervolgens de objecten helemaal opschonen zodat ze klaar zijn voor D3. Vervolgens wil ik zo ver mogelijk komen met een bar chart maken in D3.

## Gedaan/Problemen
Ik begon met functies schrijven om de twee arrays met objecten (datasets) te kunnen samenvoegen op basis van de geo coordinaten. Dit lukte niet, en het duurde redelijk lang om er achter te komen waarom. Het bleek dat de geo coordinaten die de API terug stuurde net anders waren dan de coordinaten die ik er heen stuurde. Hierdoor kon ik niet uitvinden welke objecten bij elkaar hoorde. Gelukkig realiseerde ik me dat de objecten van beide arrays op dezelfde volgorde zouden moeten staan. Gelukkig was dit zo en kon ik ze op basis van index met elkaar mergen.

Vervolgend ben ik aan de slag gegaan met de D3 video's van Curran. Ik ben momenteel bezig met de bar chart, en ik gebruik hierin mijn eigen data waardoor dit een goede basis vormt voor de datavisualisatie die ik wil gaan vormen.

## Geleerd
- De API stuurt niet dezelfde coordinaten terug
- een basis in D3 waarmee ik kan beginnen
- een simpele `reduce` functie in mijn code toe te passen

# WO 11-11-20
## Doel
De bar chart afmaken, en hier interactie aan toevoegen zodat ik me donderdag kan focussen op het afmaken van de wiki en README

## Gedaan/Problemen
Het is mij vandaag gelukt om de bar chart af te maken, maar er zit nog geen interactie in verwerkt. D3 vind ik lastiger dan verwacht, en ik kan mij vandaag niet helemaal focussen. Ook ben ik achter een probleem in mijn data filter functies gelopen. Het lukt mij niet om bepaalde objecten te mergen gebaseerd op bijvoorbeeld de stadsnaam. 

Het gaat mij niet lukken om vrijdag de beoordeling te halen, aangezien ik mij morgen ga focussen op het afmaken van de wiki.

## Geleerd
- D3 kennis verder uitgewerkt met behulp van Curran
