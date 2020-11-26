## Wat is update
Een complete update cycle wordt een data join genoemd. Een data join geeft je de mogelijkheid om data in UI toe te voegen, te updaten en te verwijderen. Met join kun je er voor zorgen dat de elementen van in de DOM een relatie houden met de data die je update. In D3 kun je ook de `join()` functie gebruiken die `enter`, `update` en `exit` allemaal in een uitvoert.

## Mijn toepassing van een update pattern
Ik gebruik D3 in een Vue project, maar het updaten van de data en de DOM wordt uitgevoerd door D3. In 


De update functie wordt wel aangeroepen door Vue door het in de `update()` functie te zetten die bijhoudt of er data veranderd. In de HTML heb ik een event listener staan die de functie `updateAxis` uitvoert:
```html
<template>
  <h3>Rolstoel toegankelijke parkeerplaatsen in {{ currentColumn }}</h3>

  <div class="btn-group">
    <button @click="updateAxis">Steden</button>
    <button @click="updateAxis">Provincies</button>
  </div>
  <svg></svg>
</template>
```

- hoe zet ik data in mn method chain