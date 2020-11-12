Ik heb console.save gebruikt om de opgehaalde data van de API op te slaan als json. Ik had geleerd dat als je een bepaald javascript bestand opslaat als snippet in Google Chrome dan kun je via console.save json exporteren. 

De code:

[Bron](https://coderwall.com/p/prhwzg/add-console-save-to-chrome)
```js
(function(console){

    console.save = function(data, filename){

        if(!data) {
            console.error('Console.save: No data')
            return;
        }

        if(!filename) filename = 'console.json'

        if(typeof data === "object"){
            data = JSON.stringify(data, undefined, 4)
        }

        var blob = new Blob([data], {type: 'text/json'}),
            e    = document.createEvent('MouseEvents'),
            a    = document.createElement('a')

        a.download = filename
        a.href = window.URL.createObjectURL(blob)
        a.dataset.downloadurl =  ['text/json', a.download, a.href].join(':')
        e.initMouseEvent('click', true, false, window, 0, 0, 0, 0, 0, false, false, false, false, 0, null)
        a.dispatchEvent(e)
    }
})(console)
```
## gebruikt console.save
### Stap 1
Sla de code hierboven op als snippet in Google Chrome als JS bestand

### Stap 2
Log het object/de array die je als json wil naar de console

### Stap 3
Vervolgens moet je het object/de array opslaan als global variable in de browser

### Stap 4 
Run het bestand dat je als snippet hebt opgeslagen

### Stap 5
Type `console.save(<global variable name>, "fileName.json")`