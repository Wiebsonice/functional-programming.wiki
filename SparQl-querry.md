Voor mijn concept heb ik het materiaal, de datum, en de locatie nodig. Optioneel is de naam en afbeelding. Ik heb hier een SparQl query voor geschreven waar ik 8354 resultaten uit krijg. Genoeg in mijn oven om een data visualisatie mee te maken.
  
## De SparQl Query
Hier kun je mijn hele query zien, deze hak ik in stukjes om hem wat duidelijker te maken.

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX gn: <http://www.geonames.org/ontology#> 
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
SELECT ?type ?title ?mediumLabel ?img ?landLabel ?date ?lat ?long WHERE {
   VALUES ?type {"beeld" "Godenbeeld" "Beeld"} .
   FILTER (!REGEX(?date, "[NI]")) . 
#   FILTER (REGEX(?mediumLabel, "snijden", "krassen")) .
  FILTER (REGEX (?mediumLabel, "ijzer") ||
        REGEX (?mediumLabel, "brons") ||
        REGEX (?mediumLabel, "hout") ||
        REGEX (?mediumLabel, "aarde") ||
        REGEX (?mediumLabel, "aardewerk") ||
        REGEX (?mediumLabel, "klei") ||
        REGEX (?mediumLabel, "koper") ||
        REGEX (?mediumLabel, "goud") ||
        REGEX (?mediumLabel, "Papier maché")
) .
   
   ?cho dc:type ?type .
   ?cho dc:title ?title .
   ?cho dct:created ?date .
   ?cho dct:medium ?medium .
   ?medium skos:prefLabel ?mediumLabel .
   ?cho edm:isShownBy ?img .
   ?cho dct:spatial ?plaats .
   ?plaats skos:exactMatch/gn:parentCountry ?land .
   ?land gn:name ?landLabel .
   ?plaats skos:exactMatch/wgs84:lat ?lat .
   ?plaats skos:exactMatch/wgs84:long ?long .
  
}
```

### Prefixes 
Om gebruik te maken van termen is het gebruikelijk variabele aan te maken om dingen op te zoeken. Dat doe je in de prefixes.

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX gn: <http://www.geonames.org/ontology#> 
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
```

Als we de eerste nemen kun je zien dat `rdf:` de variabele is die verwijst naar iets op `http://www.w3.org/1999/02/22-rdf-syntax-ns#`
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
```

### Mijn select en filters
Ik geef in de select aan welke waarden ik nodig heb, en met filters schoon ik dit op.
   
**Select**  
Hier speceficeer ik welke waarden ik terug wil in de objecten
```sparql
SELECT ?type ?title ?mediumLabel ?img ?landLabel ?date ?lat ?long WHERE {
...
}
```
  
**Select**  
Hier filter ik bepaalde dingen uit de selectie
```sparql
# Ik wil alle voorwerpen die "Beeld", "beeld" of "Godenbeeld" als type hebben.
VALUES ?type {"beeld" "Godenbeeld" "Beeld"} .
   # Ik wil alleen de waarde meekrijgen als deze NIET "[NI]" als waarde heeft bij ?date
   FILTER (!REGEX(?date, "[NI]")) . 
   # Ik wil alleen de materialen die als ?mediumLabel waarde een van de volgende heeft.
   FILTER (REGEX (?mediumLabel, "ijzer") ||
        REGEX (?mediumLabel, "brons") ||
        REGEX (?mediumLabel, "hout") ||
        REGEX (?mediumLabel, "aarde") ||
        REGEX (?mediumLabel, "aardewerk") ||
        REGEX (?mediumLabel, "klei") ||
        REGEX (?mediumLabel, "koper") ||
        REGEX (?mediumLabel, "goud") ||
        REGEX (?mediumLabel, "Papier maché")
) .
```

### En tenslotte data hooken aan variabelen.
Hier is alle logica voor sparQl die verteld waar welke data gehookt moet worden aan welke variabele.
```sparQl
   ?cho dc:type ?type .
   ?cho dc:title ?title .
   ?cho dct:created ?date .
   ?cho dct:medium ?medium .
   ?medium skos:prefLabel ?mediumLabel .
   ?cho edm:isShownBy ?img .
   ?cho dct:spatial ?plaats .
   ?plaats skos:exactMatch/gn:parentCountry ?land .
   ?land gn:name ?landLabel .
   ?plaats skos:exactMatch/wgs84:lat ?lat .
   ?plaats skos:exactMatch/wgs84:long ?long .
```

## And that's it!
Mij sparQl query op moment. Deze kan nog verschillen maar mijn `json` data is gebaseerd op deze query.