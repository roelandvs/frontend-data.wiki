Zelf was ik aan het begin van dit blok alleen bekend met de standaard `for loop`, dus ik wilde meerdere manieren leren en begrijpen om data uit de survey dataset te filteren.

Ik heb mij gefocust op: 
- `for loop` (al bekend) 
- `for-in loop`
- `for-of loop`
- `.map`

### For loop
```js
let surveyData = data;
let oogKleurAntwoord = [];

for (var i = 0; i < surveyData.length; i++) {
  oogKleurAntwoord.push(surveyData[i].oogKleur.toUpperCase().replace(/ /g, ''));
};
```
De normale for loop was al bekend en gelijk gelukt. Hierbij loop je door het `surveyData` object door de variabele `i` telkens een te verhogen totdat `i` groter is dan het aantal properties is `surveyData`. De uitkomsten van de loop worden vervolgens in de array `oogKleurAntwoord` gepusht.

### For-in loop
```js
let surveyData = data;
let oogKleurAntwoord = [];

for (answer in surveyData) {
  oogKleurAntwoord.push(surveyData[answer].oogKleur.toUpperCase().replace(/ /g, ''));
}
```
Een for-in loop is bijna een andere manier van de for loop schrijven waarbij `answer` dient als een vervanging van de variabele `i`. Als je `answer` dus in een `console.log` plaatst zie je dat `answer` een variabel is die steeds optelt. Een voordeel van `for-in` t.o.v een normale `for` loop is dat je niet zelf hoeft te noteren tot welke waarde van de `answer` variabele er geteld moet worden. Je kunt echter een `for-in` loop alleen gebruiken bij het loopen over objecten aangezien het over de `key` properties loopt. Het is dus niet te gebruiken voor arrays.

### For-of loop
```js
let surveyData = data;
let oogKleurAntwoord = [];

for (answer of surveyData) {
  oogKleurAntwoord.push(answer.oogKleur.toUpperCase().replace(/ /g, ''));
};
```
Bij for-of dient `answer` niet als een cijfer die loopt door het object, maar weergeeft het gelijk de waardes. Als je dus `answer` in een `console.log` stopt krijg je gelijk de waarde van de key, en niet de index. Een `for-of` loop is dus wel te gebruiken om de waardes uit een array te krijgen.

[Bron van for loops (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)

### Map
```js
const oogKleurAntwoord = surveyData.map(answer => answer.oogKleur.toUpperCase().replace(/ /g, ''));
```
`Map` maakt een nieuwe array aan door de `key` en `value` van een object te onthouden. In deze gemaakte array worden de values geplaatst die je specificeert. Zo wordt er hier een array gemaakt met de waarde van `oogKleur` in hoofdletters, en worden alle spaties ook vervangen door niets. De werking van `.map` begrijp ik nog niet helemaal exact, maar ik kan het wel gebruiken.

Het inladen van de `oogKleur` kolom is dus gelukt, en ik heb vandaag ook het eerste deel gefilterd. Tot nu heb ik alleen de juiste hexadecimale waardes er uit gefilterd met deze code:
```js
let juisteHexWaardes = [];
let onjuisteHexWaardes = [];

for (kleurHex of oogKleurAntwoord) {
  if (kleurHex.startsWith('#') === true && kleurHex.length === 7) {
       juisteHexWaardes.push(kleurHex);
     } else {
  }
};
```
[Bron van map informatie (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)