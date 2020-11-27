## Wat is update
Een complete update cycle wordt een data join genoemd. Een data join geeft je de mogelijkheid om data in UI toe te voegen, te updaten en te verwijderen. Met join kun je er voor zorgen dat de elementen van in de DOM een relatie houden met de data die je update. In D3 kun je ook de `join()` functie gebruiken die `enter`, `update` en `exit` allemaal in een uitvoert. 

(Als voorbeeld van mijn statische D3 visualisatie heb ik [currans video](https://www.youtube.com/watch?v=NlBt-7PuaLk&ab_channel=CurranKelleher) gebruikt).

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

In de `update()` functie staat nog een stuk meer aangezien ik niet alleen de bars moet updaten, maar ook de assen nieuwe waardes moeten nieuwe waarden meekrijgen:
```js
  updated() {
    let column = this.currentColumn;
    // Selects which dataset is being used
    let data = column === 'Steden' ? this.data[0] : this.data[1]
    const g = select('svg > g');
    //bepaald wat de schaal is van de x-as
    const xScale = scaleLinear()
      .domain([0, max(data, row => row.capacity)])
      .range([0, innerWidth]);

    //bepaald wat de schaal is van de y-as en of er state
    const yScale = scaleBand()
      .domain(data.map(row => column === 'Steden' ?  row.city : row.state))
      .range([0, innerHeight])
      .padding(0.2)

    //call is a function that takes a function, and envokes it with the selection before the .call
    //y-as
    g.select('.axis-left').call(axisLeft(yScale))
      .selectAll('.tick line')
      .remove();

    //x-as
    g.select('.axis-bottom').call(axisBottom(xScale))
      .attr('transform', `translate(0, ${innerHeight})`)
      .append('text')
        .attr('y', 50)
        .attr('x', innerHeight / 2 + 90)
        .attr('class', 'label')
        .text('Aantal parkeerplaatsen (rolstoel toegankelijk)')

   g.append('text')
  }
```

Verder staat ook nog apart van de `update()` functie de code van D3 die slechts 1 keer moet runnen. Bijvoorbeeld wil ik niet dat elke keer opnieuw een svg aangemaakt wordt, of dat de assen elke keer opnieuw getekend worden. Deze code staat in `mounted()`

```js
mounted() {
  //Here is the d3 code that only needs to run once
  const svg = select('svg')

  svg
    .attr('viewBox', `0 0 ${width} ${height}`)

  //adds margin to group g
  const g = svg.append('g')
    .attr('transform', `translate(${margin.left}, ${margin.top})`);

  g.append('g').attr('class', 'axis-left');
  g.append('g').attr('class', 'axis-bottom');
}
```

Verder staat er nog meer code in de `update()` functie om interactie toe te voegen aan de datavisualisatie door middel van een tooltip. Dit staat op een andere wiki pagina: [hier](https://github.com/roelandvs/frontend-data/wiki/Interactie-in-D3)