Nu we de data schoon hebben en berekend kunnen we het gaan omzetten naar het juiste formaat.
 
### Hoe ziet de data er op moment uit?
voor het her formateren ziet mijn data er alsvolgt uit. Zo heb ik hem ook waarschijnlijk nodig voor de komende 2 weken.
```javascript
0: {
        "type": {
          "type": "literal",
          "value": "Beeld"
        },
        "title": {
          "type": "literal",
          "xml:lang": "ned",
          "value": "Gipsen beeld van een indiaan, een Caboclo"
        },
        "mediumLabel": {
          "type": "literal",
          "value": "ijzer"
        },
        "img": {
          "type": "literal",
          "value": "http://collectie.wereldculturen.nl/cc/imageproxy.ashx?server=localhost&port=17581&filename=images/Images/TM//tm-4356-72.jpg"
        },
        "landLabel": {
          "type": "literal",
          "value": "Brazil"
        },
        "date": {
          "type": "literal",
          "value": "voor 1977"
        },
        "lat": {
          "type": "literal",
          "value": "-8.05389"
        },
        "long": {
          "type": "literal",
          "value": "-34.88111"
        }
},
1: {...},
2: {...},
```
  

Dit ga ik omzetten naar een mooier formaat. (Dit is niet voor de statische visualisatie, maar voor de latere dynamische visualisatie)
```javascript
function createBarChartArr(data) {
    let i = 0
    let objectsArr = []

    data.forEach(el => {
        i ++
        objectsArr.push({
            id: i,
            year: el.date.value.toString(),
            material: el.mediumLabel.value,
            cords: [{
                lat: el.lat.value,
                long: el.long.value
            }]
        });
    })
    return objectsArr
}
```

### Dat resulteert in dit formaat
Dit is nogmaals niet hetgeen wat ik gebruik voor de huidige datavis.
```javascript
objectsArr : [
  {
     id: 0,
     year: "1977",
     material: "ijzer",
     cords: [{
        lat: "52,34645",
        long: "13,23443"
     }]
  },
  {...},
  {...}
]
```

## Maarrr dit hoe is de data uit de huidige vis gemaakt?
Omdat ik hier alleen het aantal items nodig heb per materiaal heb ik dus een array nodig die er alsvolgd uit gaat zien:
```javascript
   Arr = [
      {
         ijzer: "1293",
         goud: "234",
         enz...  
       }]
```


### De createStaticBarChartArr() functie
Deze functie heb ik gebruikt om het object makkelijk te kunnen gebruiken in mijn datavis.
```javascript
function createStaticBarChartArr(data) {
    // tijdelijke Hash array
    let hashArr = {}

    // De loop die over elk data element heen gaat.
    data.forEach(el => {
        // check of de value al in de hashArr zit
        if(el.mediumLabel.value in hashArr ){
            // als de value in de hashArr zit, dan +1
            hashArr[el.mediumLabel.value] = hashArr[el.mediumLabel.value] + 1;
        }else{
            // zit deze er niet in? maak hem dan aan.
            hashArr[el.mediumLabel.value] = 1;
        }
    })

    // vorm nieuw object van de hashArr array
    
    // het maken van een nieuw object
    let newObj = []
   
    // loop over de keys van hashArr array
    Object.keys(hashArr).forEach(material => {
        // Push elk materiaal en voeg de count toe
        newObj.push({
            material,
            count: hashArr[material]
        })
    })

    return newObj
}
```

### Het resultaat
De data die ik gebruik voor de data vis ziet er na de functie zo uit:
```javascript
  newObj: [{
    {material: "klei", count: 107},
    {material: "ijzer", count: 121},
    {material: "koper", count: 163},
    {material: "brons", count: 253},
    {material: "goud", count: 296},
    {material: "aarde", count: 483},
    {material: "hout", count: 6931}
  }]
```

# De data is nu in het juiste formaat
Nu kunnen we de data doorsturen naar de D3 data vis. Dit word uitgelegd op de volgende pagina: [Using D3](https://github.com/Wiebsonice/functional-programming/wiki/D3)