## Map()
De `map()` methode maakt een nieuwe array aan op basis van de meegegeven functie die wordt toegepast op de elementen in de originele array. Je gebruikt `map()` dus niet als je wil dat er geen nieuwe array aangemaakt wordt. Hiervoor gebruik je `forEach` die vrijwel hetzelfde doet als `map()`, alleen maakt hij geen nieuwe array aan. Zowel `map()` als `forEach` zijn alleen toe te passen op arrays.

In mijn (survey data) project heb ik map toegepast om uit de complete survey data de oogkleur te halen en in een array te stoppen. Verder haal ik ook gelijk alle spaties uit de antwoorden en zet ik alles om naar hoofdletters.
```js
//deze data komt uit een ander lokaal JS bestand
let surveyData = data;

const oogKleurAntwoord = surveyData.map(answer => answer.oogKleur.toUpperCase().replace(/ /g, ''));
```
**Verbeterpunten op deze code:** Ik kan het omzetten van de waardes naar hoofdletter en verwijderen van spaties beter in aparte functies plaatsen om de code beter te kunnen hergebruiken en meer te voldoen aan functional programming.

Ook gebruik ik momenteel map om een array te overschrijven waarin de waardes in `strings` worden veranderd naar `numbers`.
```js
let rgbKleur = kleurHex.match(/(\d[\d]*)/g);
rgbKleur = rgbKleur.map(kleur => Number(kleur));
```
**Verbeterpunten op deze code:** Tijdens dit onderzoek ben ik er dus achter gekomen dat ik hier beter `forEach` kan gebruiken aangezien ik geen nieuwe array wil maken.

[Bron: MDN](https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

<br>

## Reduce()
Reduce is een functie die 2 argumenten gebruikt. Een `accumulator` en een `value`. De accumulator is het getal waarmee je wil dat de array begint. Als je geen accumulator mee geeft dan wordt de eerste waarde van een array gebruikt als accumulator gebruikt. Met reduce kun je kun je uit een array met getallen een enkele waarde halen zoals de totale waarde van de array opgeteld, het kleinste/grootste getal of de gemiddelde waarde van de array elementen.

Voorbeeld:

```js
let waardes = [1, 2, 3, 4, 5, 6];

function optellenDieHandel(acc, val) {
  return acc + val;
}

let antwoord = waardes.reduce(optellenDieHandel);

console.log(antwoord); // 21
```

[Bron: The Coding Train](https://www.youtube.com/watch?v=-LFjnY1PEDA&ab_channel=TheCodingTrain)

<br>

## Filter()
Filter maakt net als map een nieuwe array aan. De nieuwe array bestaat uit waardes die voldoen aan de functie die je gebruikt in de `.filter()`. Om filter te kunnen toepassen moet je dus een bestaande array hebben en een functie schrijven die aangeeft waar de elementen in de array aan moeten voldoen. Deze functie moet true of false returnen waarbij de elementen in die true zijn in een nieuwe array geplaatst worden, en de elementen die false zijn worden verworpen. 

Voorbeeld:

```js
var arr = [
  { id: 15 },
  { id: -1 },
  { id: 0 },
  { id: 3 },
  { id: 12.2 },
  { },
  { id: null },
  { id: NaN },
  { id: 'undefined' }
];

var invalidEntries = 0;

function filterByID(obj) {
  if ('id' in obj && typeof(obj.id) === 'number' && !isNaN(obj.id)) {
    return true;
  } else {
    invalidEntries++;
    return false;
  }
}

var arrByID = arr.filter(filterByID);
```

[Bron: MDN](https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)