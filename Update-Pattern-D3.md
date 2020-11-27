## Wat is update
Een complete update cycle wordt een data join genoemd. Een data join geeft je de mogelijkheid om data in UI toe te voegen, te updaten en te verwijderen. Met join kun je er voor zorgen dat de elementen van in de DOM een relatie houden met de data die je update. In D3 kun je ook de `join()` functie gebruiken die `enter`, `update` en `exit` allemaal in een uitvoert.

## Mijn toepassing van een update pattern
Ik gebruik D3 in een Vue project, maar het updaten van de data en de DOM wordt uitgevoerd door D3. In 


De update functie wordt wel aangeroepen door Vue door het in de `update()` functie te zetten die bijhoudt of er data veranderd. In de HTML heb ik een event listener op buttons staan die de functie `updateAxis` uitvoeren:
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

De functie `updateAxis` geeft aan wat de dataset/kolom is die moet worden geselecteerd door de inhoud van de button te bekijken:
```js
methods: {
  //e is an event
  updateAxis(e) {
    //target is the source of event
    if (e.target.innerText === "Steden") {
      this.currentColumn = "Steden"
    } else {
      this.currentColumn = "Provincies"
    }
  }
}
```
Vervolgens wordt er in `update()` (een Vue functie die elke keer runt als er een verandering in de reactive items is) bepaald welke dataset er gebruikt moet worden in de update functie:
```js
updated() {
    let column = this.currentColumn;
    // Selects which dataset is being used
    let data = column === 'Steden' ? this.data[0] : this.data[1]
```

Het updaten van de bar chart in de UI doe ik door het gebruik van een `join()` functie:
```js
g.selectAll('rect').data(data)
  //join is enter update and remove combined    
  .join('rect')
    .attr('y', row => yScale(column === 'Steden' ? row.city : row.state))
    .attr('width', row => xScale(row.capacity))
    .attr('height', yScale.bandwidth())
    .attr('fill', 'coral')
    .attr('class', 'rect');
```

- hoe zet ik data in mn method chain