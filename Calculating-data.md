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
Omdat een eeuw een iets andere berekening nodig heeft heb ik een andere functie geschreven
### Average sum
Ik heb een functie gemaakt die het gemiddelde berekent, als hij 2 waarde meekrijgt.

```javascript
// Functie average krijgt "a" en "b" mee als parameters
function average(a, b) {
    // Ik forceer de strings naar numbers met de *1
    // Hij berekent het gemiddelde en returnt deze weer terug.
    return Math.round((a*1 + b*1) /2);
}
```


#