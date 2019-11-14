## Er zijn een aantal dingen gelijk gebleven.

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
    // variabele "Cleaned Data" bevat de waarde die uit "convertData(rawData)" komt. Daar zit mijn cleaning patern in.
    let cleanedData = convertData(rawData);
}

...

// hier start ik de functie main. Deze zal een hele chain in actie zetten.
main()
```

### de convertData functie
Dit is de functie die alle nodige functies aanroept om de data schoon te maken. Ik loop er even voor je doorheen.

```javascript
function convertData(item) {
	item.map(el => {
        // Eers maak ik elk item schoon met de "clearDateString()", en sit sla ik op.
        var clearedStringsDate = clearDateString(el.date)

        // Ik maak ook de medium strings schoon met "clearMedium()"
        var clearedStringsMedium = clearMedium(el.mediumLabel)

        // Als de strings schoon zijn ga ik aan de hand van het formaat een andere functie starten.
        // En tevens kijk ik naar of het een eeuw waarde is of niet.
        if (clearedStringsDate.eeuw == false){
            // Hier check ik of de data bestaat uit 2 jaartallen
            if (clearedStringsDate.value.includes("-")) {
                // De waarde van de string word nu de waarde die ik door een functie haal om het gemiddelde te berekenen.
                clearedStringsDate.value = splitStringCalcAverage(clearedStringsDate.value);
            }
        } else if (clearedStringsDate.eeuw == true) {
            if (!clearedStringsDate.value.includes("-")) {
                if (clearedStringsDate.value.length >= 3) {
                    clearedStringsDate.value = clearedStringsDate.value.split("2")[1]
                    // Als de waarden dus eeuwen zijn stuur ik ze door naar de functie "centuryToYear()"
                    clearedStringsDate.value = centuryToYear(clearedStringsDate.value)
                }
                clearedStringsDate.value = centuryToYear(clearedStringsDate.value)
            } else {
                // Bevat de eeuw waarde een streepje dan moet ik hem eerst aanpassen en het gemiddelde berekenen.
                clearedStringsDate.value = centuryAverageSplitCalc(clearedStringsDate.value)
            }
        }
	})

	let newArr = item;
	return newArr;

}
```


### Slim trucje om te kijken of de waarde voor Christus was of een eeuw bevat
Omdat de jaren dus soms ook eeuw of voor Christus bevat moet ik dit wel bewaren maar niet in de waarde string hebben. Dat check ik dus met deze functie, als dat zo is geef ik hem een nieuwe waarde.

```javascript
function clearDateString(data) {
    // Ik zet alle data om naar lowercase
    data.value = data.value.toLowerCase();

    if(data.value && typeof data.value === "string") {
        // Ik haal de spaties weg
        data.value = data.value.replace(/\s+/g, '');

        // BC / AD checker
        if (data.value.includes("bc")) {
            // zit bc in de string? dan is "bcvalue: true"
            data.bcValue = true
            data.value = data.value.replace('bc', "");
            if (data.value.includes("ad")) {
                data.adValue = true
                data.value = data.value.replace('ad', "");
            } else {
                data.adValue = false
            }
        } else {
            data.bcValue = false
        }

        // Is de waarden een eeuw?
        if (data.value.includes("eeuw")) {
            // Eeuw waarde op true
            data.eeuw = true
            data.value = data.value.replace('eeuw', "");
        } else if (data.value.includes("th")) {
            data.value = data.value.replace(/\t.*/,'');
            data.eeuw = true
        } else {
            data.eeuw = false
        }

        {... < Maak strings schoon> ...}
    }

    return data
}
```


### Maar de strings moeten nu nog schoon!
We hebben nu vast gesteld of de waarde eeuw of voor en na christus is, nu moeten we nog de rare tekens weg halen. Ik haal hier aan de hand van een array de caracters die ik in een array gezet heb weg.
```javascript
function clearDateString(data) {
    // Ik zet alle data om naar lowercase
    data.value = data.value.toLowerCase();

    if(data.value && typeof data.value === "string") {
        // replace loop met een array en RegExp
        var replaceArr = ["a","b","c","d","e","f","g","h","i","j","k","l","f","g","h","i","j","k","l","m","n","o","p","q","r","s","t","u","v","w","x","y","z", /\(/, /\)/, /\./, , /\?/]
        replaceArr.forEach(el => data.value = data.value.replace(new RegExp(el, "g"), ""))

        // Replace / met -
        if (data.value.includes("/")) {
            data.value = data.value.replace('/', "-");
        }
    }

    return data
}
```
  
### Hoe zit het dan met de materialen?
Omdat er verschillende soorten ijzer gebruikt zijn heb ik die gelijk getrokken met een functie geschreven die deze data schoon maakt.

```javascript
function clearMedium(data) {
    // Data naar lowercase
    data.value = data.value.toLowerCase();

    // Array met woorden die ik ga gebruiken als categorieen.
    var replaceArr = ["ijzer","hout","brons","aarde", "klei", "koper", "goud", "papier"]

    // Een loop over de replaceArr heen
    replaceArr.forEach(el => {
        // Als het item uit de array in de data zit,
        if (data.value.includes(el)) {
            // maak de data dan de catagorie die gevonden is.
            data.value = el
        }
    })
    return data
}
```
Dus als een object als data "ijzerdraad" had, word dit aangepast naar "ijzer".

# Dat was het!
Nu is de data schoon en kunnen we er allerlei berekeningen mee gaan uitvoeren! Lees dat hier: [Calculating data](https://github.com/Wiebsonice/functional-programming/wiki/Calculating-data)