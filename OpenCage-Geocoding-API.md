## Waarom deze API
Om de geo locaties uit de RDW dataset om te zetten naar plaatsnamen heb ik [OpenCage Geocoding API](https://opencagedata.com/api) gebruikt. In eerste instantie wilde ik de Google Maps API gebruiken, maar om een account aan te maken moet je je credicard gegevens invoeren en ik heb geen creditcard. Verder moest de request ook niet verplicht komen vanaf een https. Dit was voor mij ook noodzakelijk.

## Data request
Om een request te doen moet de URl er zo uitzien:  
https:/api.opencagedata.com/geocode/v1/json?q= **LAT** + **LNG** &key= **YOUR-API-KEY**

Om de API-KEY niet in de url te hebben staan in de code gebruik ik een `.env` bestand.

Om mijn elk object in mijn dataset naar de API te sturen moet ik dus een functie schrijven die elke keer een URL genereert met de geo informatie van elke object.

Deze API had echter wel twee beperkingen:
- max 2500 requests per dag
- max 1 request per seconde

Ik moest dus er voor zorgen dat de api url gegeneerd wordt, en dat deze om (minimaal) de seconde een fetch doet naar de API.

## De code
In de eerste functie wordt de url gegenereerd en wordt er een timeout gebruikt van 2 seconde zodat er niet te snel achter elkaar request gedaan. In de tweede functie wordt de data gefetcht van de API, en in de laatste functie push ik de data naar een array, en controleer ik of de array een lengte heeft van 1003. Als dit het geval is log ik de data naar de console. Zodra de data naar de console gelogd is kan ik vanuit de console de data als json opslaan door het gebruik van [console.save]().
```js
import dotenv from 'dotenv'
let allAPIData = [];


// delayed forEach loop from https://travishorn.com/delaying-foreach-iterations-2ebd4b29ad30
function createAPIUrl(dataset) {
    console.log('het proces is gestart');
    dataset.forEach((entry, i) => {
        setTimeout(() => {
            const geoData = entry.lat + '+' + entry.lng;
            const APIUrl = 'https://api.opencagedata.com/geocode/v1/json?q=' + geoData + '&key=' + process.env.API_KEY;
            fetchAPI(APIUrl);
        }, i * 2000)
    })
};

function fetchAPI(url) {
    const APIAnswer = fetch(url);
    APIAnswer.then(answer => {
        turnToJSON(answer);
    });
};

function turnToJSON(answer) {
    const answerJSON = answer.json();
    answerJSON.then(answer => {
        let cityInfo = answer.results[0].components;
        let geometry = answer.results[0].geometry;

        allAPIData.push({
            cityInfo,
            geometry
        });

        if (allAPIData.length >= 1003) {
            console.log(allAPIData);
        }
    })
};
```

## Geleerd
Ik had buiten de RDW data nog nooit een API gebruikt. Ik heb dus geleerd om API's op te zoeken en vooral om te bekijken hoe je de data moet opsturen. Verder heb ik ook geleerd dat je een beperkt aantal requests mag doen en geblokkeerd kan worden als je te veel requests doet in een bepaalde tijd.
