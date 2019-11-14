### Welke functie moet gedaan worden?
Omdat ik verschillende soorten waarden heb moet ik die gelijk gaan trekken. Ik heb aan de hand van if statements verschillende functies geschreven.
```javascript
        if (clearedStringsDate.eeuw == false){
            if (clearedStringsDate.value.includes("-")) {
                clearedStringsDate.value = splitStringCalcAverage(clearedStringsDate.value);
            }
        } else if (clearedStringsDate.eeuw == true) {
            if (!clearedStringsDate.value.includes("-")) {
                if (clearedStringsDate.value.length >= 3) {
                    clearedStringsDate.value = clearedStringsDate.value.split("2")[1]
                    clearedStringsDate.value = centuryToYear(clearedStringsDate.value)
                }
                clearedStringsDate.value = centuryToYear(clearedStringsDate.value)
            } else {
                clearedStringsDate.value = centuryAverageSplitCalc(clearedStringsDate.value)
            }
        }
```

### Geef me het gemiddelde
Terug naar de `splitStringCalcAverage(functie)`.  
Wat deze functie doet is 2 functies aanroepen, de `splitStringCalcAverage()` en de `average()`.
  
**Split de string**  
Wat doet mijn `splitStringCalcAverage()` functie?  
Voordat de string hier kan komen is hij al gecheckt of hij een `-` bevat.
```javascript
// de functie die een parameter kan meekrijgen.
function splitStringCalcAverage(data) {
    // hier split ik de string en stop ik hem in "splittedString".
    var splittedString = data.split("-")

    // Nu hij gesplit is geef ik de gesplitte strings door aan de "average()" functie
    return average(splittedString[0], splittedString[1])
}
```

### Gemiddelde jaar uit een eeuw waarde
Omdat een eeuw een iets andere berekening nodig heeft heb ik een andere functie geschreven.

```javascript
function centuryAverageSplitCalc(data) {
    // Split de eeuw string
    var splittedString = data.split("-")

    // omdat het eeuw is doe ik de berekening - 1, en om er een jaar van te maken voeg ik 50 toe om het middelste te pakken.
    return average(splittedString[0], splittedString[1]) - 1 + "50"
}
```

### Average sum
Ik heb een functie gemaakt die het gemiddelde berekent, als hij 2 waarde meekrijgt.

```javascript
// Functie average krijgt "a" en "b" mee als parameters
function average(a, b) {
    // Ik forceer de strings naar numbers met de *1
    // Hij berekent het gemiddelde en returnd deze weer terug.
    return Math.round((a*1 + b*1) /2);
}
```


# Klaar om te gebruiken toch?
Nee helaas niet, de data is wel een soort van schoon, maar ik heb besloten om het voorbeeld code stuk van d3 te gebruiken als basis. Om dat ik een statische visualisatie maak is het makkelijk om een aangepaste data array te maken voor de statische functie. Deze waarde kan ik dan dus gemakkelijk meegeven in de functie die mijn visualisatie gaat maken. Maarrrr, hoe hervorm ik deze data?  
  
 lees dat hier: [Reshaping data](https://github.com/Wiebsonice/functional-programming/wiki/Reshaping-data)