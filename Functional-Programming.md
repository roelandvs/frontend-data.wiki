## Functional Programming
Functional Programming (FP) is het proces van coderen op basis van het gebruik van `pure functions`, en het vermijden van `shared state`, `mutable data`, en `side-effects`. Een belangrijk onderdeel van FP is ook het gebruik van higher order functions zoals: `map()`, `filter()` en `reduce()`.

### Pure Functions
`pure function` zijn functies die met dezelfde input altijd dezelfde waarde terug zullen geven. Ook heeft een `pure function` geen `side-effects`. Dit betekend dat de functie geen waardes aanpast buiten de waardes waarmee de functie aangeroepen wordt. 

### Shared State
Shared state zijn variabelen, objecten of andere waardes die in een gedeelde scope staan, bijvoorbeeld de global scope. Dit moet je vermijden aangezien als je deze waardes aanpast met functies pas je telkens dezelfde waarde aan. Hierdoor weet je als de code leest niet precies wat een functie doet aangezien je niet kan zien welke 'versie' van de variabel in de shared scope je als input gebruikt.

### Mutable Data
Een `immutable` object is een object dat na creatie niet meer aangepast kan worden. Dit is een centraal begrip in FP. Ik begrijp deze echter niet helemaal aangezien ik niet begrijp doe ik het object dan in de juiste vorm krijg om hem in D3 te gebruiken.

### Side Effects
`side effects` zijn veranderingen die je functie uitvoert buiten de scope van de functie. De belangrijkste hiervan is het veranderen van variabele of objecten buiten je de meegegeven waardes waarmee de functie is aangeroepen. Ook zijn `side effects`: Loggen naar de console, een andere functie aanroepen die side effects heeft en een extern proces triggeren.

<br>

## Hoe pas ik dit toe?
### Pure Functions
In mijn functies pas ik alleen waardes aan waarmee de functies worden aangeroepen. Ik pas dus geen externe waardes aan. Verder geven de functies altijd dezelfde waardes terug met de input waarmee ze worden aangeroepen. Voorbeeld van pure functies uit mijn code:
```js
getData(endpoints)
	.then(response => makeJSON(response))
	.then(RDWData => filterEntries(RDWData, usefullColumns))
	.then(RDWFilteredEntries => mergeObjects(RDWFilteredEntries))
	.then(RDWSingleObject => filterGeoLocations(RDWSingleObject))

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

### Shared State
Ik heb shared state vermeden door geen variabele of objecten in de global scope te hebben staan die ik in functies aanpas. Dit is alle code die buiten functies staan, en deze worden niet aangepast in een functie:
```js
const endpoints = [
	"https://opendata.rdw.nl/resource/b3us-f26s.json?$limit=2000", 
	"https://opendata.rdw.nl/resource/nsk3-v9n7.json?$limit=7000"
];

const usefullColumns = [
	"areaid", 
	"capacity", 
	"disabledaccess", 
	"areageometryastext", 
];

//geoData is data I saved locally that I received from an API
const geoData = geoAPI;
```

### Mutable data
Dit begrip begrijp ik niet volledig aangezien ik wel objecten aanpas in mijn code, wat ook de bedoeling is. Wel zijn alle waardes in de global scope gedefinieerd met `const` zodat deze niet aangepast kunnen worden.

### Side effects
Zoals ik ook bij het kopje pure functions heb uitgelegd gebeurd het transformeren en cleanen van de data allemaal binnen de functies en wordt dit alleen gedaan met de data waarmee de functie aangeroepen wordt.

https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0#:~:text=Functional%20programming%20(often%20abbreviated%20FP,state%20flows%20through%20pure%20functions.