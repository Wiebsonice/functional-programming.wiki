# do.Make.Data.clean()
Jup hoe ga ik mijn data schoonmaken? Eerst moet ik verschillende patronen ontdekken, deze moet ik gaan oplossen en dan kan ik berekeningen toevoegen. 

## Mijn hele code
Om het wat duidelijker uit te leggen wat ik gedaan heb ga ik de onderstaande code uitgebreider uitleggen en in stukjes hakken.  
  

```javascript
import results from './data/results.json'

const rawData = results.results.bindings

function main() {
	convertYear(rawData);
}


function splitStringCalcAverage(data) {
    var splittedString = data.split("-")
    return average(splittedString[0], splittedString[1])
}

function average(a, b) {
    // force the input as numbers *1
    return Math.round((a*1 + b*1) /2);
}

function clearDateString(data) {
    data.value = data.value.toUpperCase();


    if(data.value && typeof data.value === "string") {
        data.value = data.value.replace(/\s+/g, '');

        if (data.value.includes("BC")) {
            data.bcValue = true
            data.value = data.value.replace('BC', "");
            if (data.value.includes("AD")) {
                data.adValue = true
                data.value = data.value.replace('AD', "");
            } else {
                data.adValue = false
            }
        } else {
            data.bcValue = false
        }

        if (data.value.includes("EEUW")) {
            data.eeuw = true
            data.value = data.value.replace('EEUW', "");

            if (data.value.includes("VROEG")) {
                data.value = data.value.replace('VROEG', "");

                if (data.value.includes("E")) {
                    data.value = data.value.replace(/E/g, "");
                }
            } else if (data.value.includes("MIDDEN")) {
                data.value = data.value.replace('MIDDEN', "");
                if (data.value.includes("E")) {
                    data.value = data.value.replace(/E/g, "");
                }
            } else if (data.value.includes("E")) {
                data.value = data.value.replace(/E/g, "");
            }

        } else if (data.value.includes("TH")) {
            data.value = data.value.replace(/\T.*/,'');
            data.eeuw = true
        } else {
            data.eeuw = false
        }

        if (data.value.includes("CA")) {
            data.value = data.value.replace('CA.', "");
        }
        if (data.value.includes("NA")) {
            data.value = data.value.replace('NA', "");
        }
        if (data.value.includes("C.")) {
            data.value = data.value.replace('C.', "");
        }
        if (data.value.includes("D")) {
            data.value = data.value.replace('D', "");
        }
        if (data.value.includes("CIRCA")) {
            data.value = data.value.replace('CIRCA', "");
        }
        if (data.value.includes("(VOOR")) {
            data.value = data.value.replace('(VOOR', "");
        }
        if (data.value.includes("VOOR")) {
            data.value = data.value.replace(/VOOR/g, "");
        }

        if (data.value.includes("ST")) {
            data.value = data.value.replace('ST', "");
        }


        if (data.value.includes("(")) {
            data.value = data.value.replace(/ *\([^)]*\) */g, '');
        } else if (data.value.includes(")")) {
            data.value = data.value.replace(")", '');
        }


        if (data.value.includes("-")) {
            data.value = data.value.replace('CIRCA', "");
        }
        if (data.value.includes("/")) {
            data.value = data.value.replace('/', "-");
        }

        if (data.value.includes("?")) {
            data.value = data.value.replace('?', "");
        }
        if (data.value.includes("20-20THCNTURY")){
            data.value = data.value.replace('20-20THCNTURY', "20");
            data.eeuw = "0"
        }
        if (data.value.includes("SCHAAL") || data.value.includes("2HLFT19")) {
            data.value = "0"
        }
    }

    return data
}


function convertYear(item) {
	item.map(el => {

        var clearedStrings = clearDateString(el.date)

        if (clearedStrings.value.includes("-")) {
            if (clearedStrings.eeuw == false){
                clearedStrings.value = splitStringCalcAverage(clearedStrings.value);
                console.log(clearedStrings.value)
            }
        }
	})
	let newArr = item;
	return newArr;
}

main();

```

## Flink stuk code toch?
Maar wat houd de code in? Waar haal ik mijn `.json` op? en hoe bewerk ik deze?

### Json file
Eerst haal ik mijn data op uit het json file, en assign ik deze aan een variabele.
``` javascript
// Import de json file
import results from './data/results.json'

// assign de json data aan de variabele "rawData"
const rawData = results.results.bindings
```

### Higher order functions.
Omdat ik het functionele programmeren wil toepassen met higher order functions heb ik eerst de `main` function geschreven.
```javascript
// De main function waar ik alle data cleaning functions in kan plaatsen. Nu staat er alleen een functie in om de years op te schonen. 
// die functie heet convertYear(), deze krijgt de data mee als een parameter.
function main() {
	convertYear(rawData);
}

...

// hier start ik de functie main. Deze zal een hele chain in actie zetten.
main()
```

### de convertYear functie
Dit is de functie die alle nodige functies aanroept om de data schoon te maken. Ik loop er even voor je doorheen.

```javascript
// Functie aangemaakt, met parameter item. (hij krijgt de "rawData" mee)
function convertYear(item) {
        // Een loopje die over alle items uit de data heen gaat die hij meegeeft. En kan het ook gelijk bewerken in het object.
	item.map(el => {

        // De schoonmaak functie die de date string schoon gaat maken word hier aangeroepen en gestored in een var.
        // Deze krijgt de .date waarde mee van het huidige element.
        var clearedStrings = clearDateString(el.date)

        // Hier check ik of de data bestaat uit 2 jaartallen
        if (clearedStrings.value.includes("-")) {

            // als dat zo is en de waarde ".eeuw" is false dan gaat hij het gemiddelde berekenen.
            if (clearedStrings.eeuw == false){
                
                // De waarde van de string word nu de waarde die ik door een functie haal om het gemiddelde te berekenen.
                clearedStrings.value = splitStringCalcAverage(clearedStrings.value);
            }
        }
	})
        // Ik geef de aangepaste items door aan de variabele "newArr" en deze return ik.
	let newArr = item;
	return newArr;
}
```

### Slim trucje om te kijken of de waarde voor Christus was of een eeuw bevat
Omdat de jaren dus soms ook eeuw of voor Christus bevat moet ik dit wel bewaren maar niet in de waarde string hebben. Dat check ik dus met deze functie, als dat zo is geef ik hem een nieuwe waarde.

```javascript
// Bevat de string "BC" - voor Christus
if (data.value.includes("BC")) {
            // Zet dan .bcValue op true
            data.bcValue = true

            // en haal BC weg uit de string
            data.value = data.value.replace('BC', "");
  
            // bevat hij ook nog AD
            if (data.value.includes("AD")) {
                // Zet adValue op true
                data.adValue = true
                // En haal AD weg
                data.value = data.value.replace('AD', "");
            } else {
                // Als dat niet zo is, zet ik adValue op false
                data.adValue = false
            }
        } else {
           // Als dat niet zo is, zet ik bcValue op false
            data.bcValue = false
        }
        
        Dit doe ik ook met eeuw.
        if (data.value.includes("EEUW")) {
            data.eeuw = true
            data.value = data.value.replace('EEUW', "");

            if (data.value.includes("VROEG")) {
                data.value = data.value.replace('VROEG', "");

                if (data.value.includes("E")) {
                    data.value = data.value.replace(/E/g, "");
                }
            } else if (data.value.includes("MIDDEN")) {
                data.value = data.value.replace('MIDDEN', "");
                if (data.value.includes("E")) {
                    data.value = data.value.replace(/E/g, "");
                }
            } else if (data.value.includes("E")) {
                data.value = data.value.replace(/E/g, "");
            }

        } else if (data.value.includes("TH")) {
            data.value = data.value.replace(/\T.*/,'');
            data.eeuw = true
        } else {
            data.eeuw = false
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


## Dat was het!
Dit was de data cleaning die ik heb gemaakt, deze kan wel en zal zeker nog aangepast worden. Ik vond het wel lastig om op deze manier te denken omdat ik niet echt functional programming gewend ben. Maar heb we het gevoel dat ik iets leuks gemaakt heb.