## Functional Programming
Functional Programming (FP) is het proces van coderen op basis van het gebruik van `pure functions`, en het vermijden van `shared state`, `mutable data`, en `side-effects`. Een belangrijk onderdeel van FP is ook het gebruik van higher order functions zoals: `map()`, `filter()` en `reduce()`.

### Pure Functions
`pure function` zijn functies die met dezelfde input altijd dezelfde waarde terug zullen geven. Ook heeft een `pure function` geen `side-effects`. Dit betekend dat de functie geen waardes aanpast buiten de waardes waarmee de functie aangeroepen wordt. 

### Shared State
Shared state zijn variabelen, objecten of andere waardes die in een gedeelde scope staan, bijvoorbeeld de global scope. Dit moet je vermijden aangezien als je deze waardes aanpast met functies pas je telkens dezelfde waarde aan. Hierdoor weet je als de code leest niet precies wat een functie doet aangezien je niet kan zien welke 'versie' van de variabel in de shared scope je als input gebruikt.

### Mutable Data
### Side Effects

<br>

## Hoe pas ik dit toe?
