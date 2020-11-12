Het cleanen van de RDW data en dit in de vorm krijgen die ik wil heb ik gedaan door middel van meerdere functies. Ik zal mijn proces in stappen uitleggen waarbij ik per functie (die de data aanpast) uitleg wat deze functie doet en hoe de data aangepast is. Voordat ik begonnen was met het filteren van beide datasets zag de data (van slechts 1 object) er zo uit (2 datasets):
```js
//dataset Parkeergebied Specificaties
{
    areaid: "599_KRZM"
    areamanagerid: "599"
    capacity: "1700"
    chargingpointcapacity: "4"
    disabledaccess: "0"
    enddatespecifications: "20991231235959"
    maximumvehicleheight: "0"
    startdatespecifications: "20141101000000"
}

//dataset Geometrie Gebied
{
    areageometryastext: "POINT (6.8635054 53.325557274)"
    areaid: "3_PRSTA"
    areamanagerid: "3"
    startdatearea: "2015-05-01T00:00:00.000"
}
```

<br>

## Stap 1: Filter de punten in de datasets
Bij de eerste stap zorg ik er voor dat er in de dataset alleen de kolommen over blijf die ik wil gebruiken. Ik gebruik daarom `.map` op beide endpoints (datasets) zodat ik in elk object alleen de `usefullColumns` return. Dit is een array met alle namen van de kolommen die ik wil gebruiken. Deze kolommen plaats ik vervolgens in een object (`newEntry`) die telkens gereturnt wordt. Daardoor houdt ik alleen de waardes in beide datasets over die ik nog wil gebruiken.

```js
getData(endpoints)
  .then(response => makeJSON(response))
  .then(RDWData => filterEntries(RDWData, usefullColumns))

function filterEntries(RDWArray, columnNames) {
    return RDWArray.map(endpoint => {
        return endpoint.map(entry => {
            let newEntry = {};

            columnNames.forEach(column => {
                if (entry[column]) {
                    newEntry[column] = entry[column];
                }
            })
            
            return newEntry;
        })
    });
};
```
```js
//dataset Parkeergebied Specificaties
{
    areaid: "599_KRZM"
    capacity: "1700"
    disabledaccess: "0"
}

//dataset Geometrie Gebied
{
    areageometryastext: "POINT (6.8635054 53.325557274)"
    areaid: "3_PRSTA"
}
```

<br>

## Stap 2: Merge de 2 objecten
Bij de tweede stap merge ik de twee gefilterde datasets. In `let locationItem` vergelijk ik of de areaid van beide datasets matchen, en als dat het geval is dan merge ik ze met elkaar. Aan het einde van de map functie plaats ik nog een filter aangezien de items die niet matchen undefined returnen. 

```js
function mergeObjects(dataset) {
    let accessDataset = dataset[0];
    let locationDataset = dataset[1];

    return accessDataset.map(entry => {
        let locationItem = locationDataset.find(item => item.areaid === entry.areaid);

        if (locationItem) {
            const mergedItem = {...entry, ...locationItem};
            return mergedItem;
        }
    }).filter(entry => entry !== undefined);
};
```
```js
//dataset
{
    areageometryastext: "POINT (4.534210677 51.921013802)"
    areaid: "599_KRZM"
    capacity: "1700"
    disabledaccess: "0"
}
```

<br>

## Stap 3: Clean de geo locaties
Om een API te kunnen gebruiken moeten de `areageometryastext` gefilterd worden zodat er alleen de latitude en longitude over blijven. Dit wordt gedaan door met RegEx uit de string alle cijfers en punten die elkaar opvolgen er uit te filteren. Vervolgens zet ik de string om naar cijfers door `+` te gebruiken dat op `toNumber` neerkomt. Vervolgens restructure ik de data door de twee nieuwe waardes op slaan in een entry genaam geo.

```js
function filterGeoLocations(dataset) {
    return dataset.map(entry => {
        //RegEx is geschreven door Jonah Meijers
        const geoLocation = entry.areageometryastext.match(/\d+\.\d+/g);
        const lng = +geoLocation[0];
        const lat = +geoLocation[1];

        entry.geo = [lat, lng];
        return entry;
    });
};
```
```js
//dataset
{
    areageometryastext: "POINT (4.534210677 51.921013802)"
    areaid: "599_KRZM"
    capacity: "1700"
    disabledaccess: "0"
    geo: [51.921013802, 4.534210677]
}
```

<br>

## Stap 4: Merge dataset met data uit Geo API
Tussen deze stappen in heb ik de data uit de API opgehaald. Dit leg ik op [deze]() pagina uit. Ik heb lang geprobeerd om de datasets te mergen op basis van de geo locaties in beide datasets. Het bleek echter dat de geo locaties die de dataset terug gaf niet exact hetzelfde waren. Hierdoor merge ik het op basis van de index, aangezien de data die ik naar API opstuurde in dezelfde volgorde stond. Ik gebruik hier `reduce` zodat ik de `index` kan gebruiken als derde argument. Hiermee zorg ik er voor dat de objecten die gemerged worden dezelfde index hebben.
```js
function mergeGeoData(RDWdataset, geoDataset) {
    return RDWdataset.reduce((acc, cur, i) => {
        const mergedItem = {...cur, ...geoDataset[i]};
        acc.push(mergedItem);
        return acc;
    }, []);
};
```
```js
//dataset
{
    areageometryastext: "POINT (4.534210677 51.921013802)"
    areaid: "599_KRZM"
    capacity: "1700"
    cityInfo: {
            ISO_3166-1_alpha-2: "NL",
            ISO_3166-1_alpha-3: "NLD",
            _category: "transportation",
            _type: "parking",
            city: "Rotterdam",
            continent: "Europe",
            country: "Nederland",
            country_code": "nl",
            neighbourhood: "Kralingen-Oost",
            parking: "P+R Kralingse Zoom",
            political_union": "European Union",
            postcode: "3062 SM",
            road: "A16",
            state: "Zuid-Holland",
            state_code: "ZH",
            suburb: "Kralingen-Crooswijk"
        }
    disabledaccess: "0"
    geo: [51.921013802, 4.534210677]
    geometry: {
           lat: 51.9210241,
           lng: 4.5341642
        }
}

```

<br>

## Stap 5: Filtering the dataset
Ik wilde het object met de data nog transformeren aangezien er erg veel nutteloze informatie in staat, en er informatie in genest zit. De plaatsnaam in de dataset had vaak een andere `key` naam. Deze wordt hier opgeslagen in `city` zodat ik dit variabel kan gebruiken bij het transformeren. Vervolgens wordt `cleanObject` gemaakt met alle data die ik wil netjes geordend, en dit wordt gereturnt. Verder filter ik nog na de `.map` functie om er voor te zorgen dat ik alleen de parkeerplaatsen over heb die toegankelijk zijn met een rolstoel.

```js
function filterAllEntries(dataset) {
    return dataset.map(item => {
        let city;

        if(item.cityInfo.town) {
            city = item.cityInfo.town;
        } else if(item.cityInfo.village) {
            city = item.cityInfo.village;
        } else {
            city = item.cityInfo.city;
        }

        let cleanObject = {
            city: city,
            disabledaccess: item.disabledaccess,
            capacity: +item.capacity,
            postcode: item.cityInfo.postcode,
            state: item.cityInfo.state,
        };

        return cleanObject;
    }).filter(item => item.disabledaccess == 1 && item.capacity != 0);
};
```
```js
//dataset
{
    capacity: 190
    city: "Rijssen"
    disabledaccess: "1"
    postcode: "7461 LA"
    state: "Overijssel"
}
```