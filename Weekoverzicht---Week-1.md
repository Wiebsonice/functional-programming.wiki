# Week 1 | 4 - 8 November 2019
Technisch gezien was dit week 3 van het werken op locatie. De aankomende weken gaan over het werken met D3 en het maken van data visualisaties. Maar om een goede datavisualisatie te maken heb je wel opgeschoonde data nodig. Want met een dataset van verschillend geformuleerde waarden kom je in een datavisualisatie niet heel ver.

## Maandag | 4 November
Maandag kregen we eindelijk snelle wifi, De mobiele hotspot zag er wel uit als een nucliere kernkop maar hij bracht ons snel internet. De maandag begon rustig, werken aan je concept van wat je wil maken als datavisualisatie . Dit moest de volgende dag voorgelegd worden aan de opdrachtgevers. Om dat ik in mijn vorige opdracht boeddha beelden heb gebruikt wilde ik iets breder gaan zitten, maar wel bij de beelden blijven. Ik wil dus een data vis maken aan de hand de beelden van het NMVC.

### Wat is D3?
> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation. - [d3js.org](https://d3js.org/)

Het is dus een javascript library die het leven van een data visualist een heel stuk makkelijker kan gaan maken. Ik heb zelf nog geen ervaring met d3 maar ben erg geïnteresseerd aan wat het me kan brengen.

  
## Dinsdag | 5 November
De dinsdag bestond vooral uit de conceptpresentatie en een inleiding to het opschonen van data. Ook kwam vandaag de discussie over wat functioneel programmeren is. 

### Concept presentatie feedback
Ik ben begonnen met 3 concepten, deze concepten zijn te lezen in de [Readme](https://github.com/Wiebsonice/functional-programming/blob/master/README.md). Ik ben van plan om het concept van de paardenrace uit te werken. Voor deze paardenrace heb ik dus het materiaal nodig van beelden, wanneer het beeld gemaakt is en optioneel in welk land deze gemaakt is. Maar daar ga ik later op in bij de sparQl query. Ik heb het concept voorgelicht aan Cindy, dat was nog dat ik de 3 verschillende concepten toe lichtte. Maar aan de hand van verkregen feedback kreeg ik dus te horen dat ze de paardenrace met materialen per jaar het interessants vond. 

### Inleiding tot data opschonen
Om data te gebruiken in D3 is het handig, en bijna noodzakelijk om je data op te schonen en gelijk te trekken. Om de data op te schonen is het erg handig om functioneel te gaan werken. Omdat ik de jaartallen nodig heb, ga ik die opschonen. Helaas is deze waarde zo breed, dat het een flinke klus gaat worden. Laurens gaf een aantal voorbeelden van hoe de data opgeschoond kan worden uit de studenten enquete. 

### Functioneel programmeren
Wat is functioneel programmeren? Functioneel programmeren is een vorm van programmeren waarbij functions alleen gebruikt worden met het doel dat de functie herbruikt kan worden. Ook word er hier gebruik gemaakt van **High order functions** dat wil zeggen dat een functie een andere functie aanroept, en deze kan dan weer een andere aanroepen. Meer over functioneel programmeren kan je lezen op [Functional Programming](https://github.com/Wiebsonice/functional-programming/wiki/Functional-VS-Object-oriented).

## Woensdag | 6 November
Woensdag was een zelf werken dag met alleen een korte presentatie van Ivo over hoe we de `lat` en `long` waardes van objecten kunnen ophalen, en een korte presentatie van Robert over hoe hij de afmetingen van een object opschoont. Ik heb mezelf vooral bezig gehouden met De juiste sparQl query te schrijven, en lokaal een project op te zetten waar ik kan beginnen met het bewerken van mijn data. 

### SparQl met Ivo
Omdat ik voor mijn concept verschillende data nodig heb over beelden had ik wat hulp nodig van Ivo, hij liet me zien hoe ik de jaartallen kan ophalen en de lat en long van mijn data selectie. Meer info en uitleg over mijn Query is te lezen op deze pagina [SparQl Query](https://github.com/Wiebsonice/functional-programming/wiki/SparQl-querry)

### RollupJs
Omdat ik eerst lokaal mijn data wil opschonen heb ik met hulp van [Kris Kuiper](#) een Rollup project opgezet. Dit is een javascript bundler die mijn files samenvoegt tot serveerbare data. Ik heb hier mijn `.json` file in kunnen laden zodat ik deze morgen kan gaan opschonen.


## Donderdag | 7 November
Donderdag stond in het beeld van het opschonen van data. Ik heb vandaag de hele dag geweid aan het opschonen van de jaartallen. Dit is aardig gelukt en volgensmij ook redelijk functioneel gedaan door mij, ik had daar alleen echt geen ervaring mee, dus dat viel wel mee!

### Data opschonen!
Welke data heb ik binnen gehaald, en hoe ga ik deze opschonen? Dit heb ik allemaal gedocumenteerd op de volgende pagina [Data Cleaning](https://github.com/Wiebsonice/functional-programming/wiki/Cleaning-data-v1).

## Vrijdag | 8 November
Vrijdag stond in het beeld van feedback gesprekken. Ik heb feedback op mijn functionele code gekregen. Zo moet ik de volgende dingen aanpassen:  
- Opschonen met een array in plaats van if statements.
- Concept uitleggen welke ik ga uitwerken.

Na het gesprek ben ik naar mijn werk gegaan, dus op naar [week 2](https://github.com/Wiebsonice/functional-programming/wiki/Weekoverzicht---Week-2).