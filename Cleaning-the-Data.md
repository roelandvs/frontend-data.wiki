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