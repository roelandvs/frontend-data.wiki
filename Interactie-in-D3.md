## Tooltip
De interactie in de datavisualisatie wordt gedaan door middel van een tooltip. Deze tooltip weergeeft welke parkeerlocaties er zijn in de steden en de capaciteit van deze parkeerlocaties. Bij de provincies toont de tooltip in welke steden er parkeerlocaties zijn en wat de capaciteit is per stad.

## Code
De tooltip die maak ik in `mounted()` aangezien de tooltip maar 1 keer aangemaakt hoeft te worden, en vervolgens moet alleen de content er van geüpdate worden op basis van waar je over heen hovert. Het aanmaken ziet er zo uit:
```js
mounted() {
  select('#app')
    .append('div')
    .attr('class', 'tooltip')
    .style('opacity', 0);
}
``` 
Vervolgens moet er in de `update()` functie er voor gezorgd worden dat de tooltip zichtbaar wordt en de juiste content krijgt op basis van waar je over heen hovert:
```js
update() {
  g.selectAll(".rect")
    .on("mouseover", (e, data) => {
      select('.tooltip').html(
        data.parkingAreas ?
        '<h4>Parkeerlocaties:</h4>' + `${data.parkingAreas.map(item =>'<p>' + item.road + ' (' + item.postcode + ')' + ': ' + item.capacity + '</p>')}` :
        '<h4>Capaciteit steden:</h4>' + `${data.citiesInState.map(item =>'<p>' + item.city + ': ' + item.capacity + '</p>')}`
      )
      .style('left', `${e.pageX}px`)
      .style('top', `${e.pageY - 28}px`)
      .style('opacity', .9)
    })
    .on("mouseout", () => {
      select('.tooltip').style('opacity', 0);
    });
}
```