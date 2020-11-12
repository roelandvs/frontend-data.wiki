`parseInt` zet hexadecimale characters om naar gehele (RGB) waardes. De hex code bestaat uit telkens koppels van 2 characters die de R, G en B  waardes weergeven. Met de index van 16 geef je aan dat het gaat om hexadecimale 'nummers' (De 16 characters van hex: 0-9 en A-F). Dus ik controleer hier alleen alleen of de eerste 2 characters van de hex code valide zijn. Bedacht later dat dit beter met regEx kon, maar ik heb dit nu succesvol toegepast. 

```js
for (kleurHex of oogKleurAntwoord) {
	if (kleurHex.startsWith('#') === true && kleurHex.length === 7 && parseInt(kleurHex.slice(1, 3), 16) <= 255) {
		juisteHexWaardes.push(kleurHex);
	} else if (kleurHex.length === 6 && parseInt(kleurHex.slice(0, 2), 16) <= 255) {
		juisteHexWaardes.push('#'.concat(kleurHex));
	} else {
		onjuisteHexWaardes.push(kleurHex);
	};
};
```

Hierna ben ik verder gegaan met de laatste foute ingevulde waarde waar een persoon een verlepte RGB waarde heeft ingevoerd: "RGB(139.69,19)" met zowel een punt als een comma. Dit heb ik opgelost door met regEx alleen alle cijfers die elkaar opvolgen er uit te halen.
```js
let juisteHexWaardes = [];
let onjuisteHexWaardes = [];

//for (kleurHex of oogKleurAntwoord) {
//	if (kleurHex.startsWith('#') === true && kleurHex.length === 7 && parseInt(kleurHex.slice(1, 3), 16) <= 255) {
//		juisteHexWaardes.push(kleurHex);
//	} else if (kleurHex.length === 6 && parseInt(kleurHex.slice(0, 2), 16) <= 255) {
//		juisteHexWaardes.push('#'.concat(kleurHex));
	} else if (kleurHex.includes('RGB') === true) { 
		let rgbKleur = kleurHex.match(/(\d[\d]*)/g);
//	} else {
//		onjuisteHexWaardes.push(kleurHex);
//	};
};
```
Wat de RegEx hier doet is alle getallen uit kleurHex halen. \d = digit, []wat daarna mag komen, *herhaal eeuwig totdat '[]' niet klopt. Je krijgt dus vervolgens `console.log(rgbKleur);  // ["139", "69", "19"]`. Vervolgens moeten de waardes in een functie gestopt worden die RGB om zet naar hex. Deze functie heb ik online gevonden. Deze functie heb ik deels aangepast. 

Mijn code was vervolgend dit:
```js
const oogKleurAntwoord = surveyData.map(answer => answer.oogKleur.toUpperCase().replace(/ /g, ''));

let juisteHexWaardes = [];
let onjuisteHexWaardes = [];

for (kleurHex of oogKleurAntwoord) {
	if (kleurHex.startsWith('#') === true && kleurHex.length === 7 && parseInt(kleurHex.slice(1, 3), 16) <= 255) {
		juisteHexWaardes.push(kleurHex);
	} else if (kleurHex.length === 6 && parseInt(kleurHex.slice(0, 2), 16) <= 255) {
		juisteHexWaardes.push('#'.concat(kleurHex));
	} else if (kleurHex.includes('RGB') === true) { 
		let rgbKleur = kleurHex.match(/(\d[\d]*)/g);

		juisteHexWaardes.push(rgbToHex(rgbKleur[0], rgbKleur[1], rgbKleur[2]));
	} else {
		onjuisteHexWaardes.push(kleurHex);
	};
};

//between "----" code from https://www.w3docs.com/snippets/javascript/how-to-convert-rgb-to-hex-and-vice-versa.html
//----
function componentToHex(c) {
  let hex = c.toString(16);

  if (hex.length == 1) {
  	hex = "0" + hex;
  } else {
  	hex;
  };

  return hex.toUpperCase();
};

function rgbToHex(r, g, b) {
  return "#" + componentToHex(r) + componentToHex(g) + componentToHex(b);
};
//-----
```
Deze code gaf geen correcte uitkomst, en ik begreep niet helemaal waarom. Vincent van Leeuwen en Jonah Meiers keken naar mijn code en vonden mijn fout. De variabele rgbKleur geen numbers returnt, maar strings. Deze moest omgezet worden naar numbers, en zij gaven mijn het advies om dit met Number() of + te doen. 

Door deze lijn code toe te voegen werkte mijn code helemaal 
```js
rgbKleur = rgbKleur.map(kleur => Number(kleur));
```