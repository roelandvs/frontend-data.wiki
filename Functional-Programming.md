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
