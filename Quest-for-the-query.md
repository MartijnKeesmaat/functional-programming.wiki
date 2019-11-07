- Eerst categorien met sub categorien
- Lukte niet omdat we niet de relatie konden ophalen van de categorien (wat hoort onder welke?)
- de hoofdcategorien wilde we ophalen door broader of narrower te gebruiken, maar lukte niet (niet elke categorie heeft dezelfde levels)
- oplossing, er is een hoofdcategorie die heet functionele ... als je dan narrow gebruikt heb je de hoofdcategorien die je op de site ziet
- samengewerkt met mohammed, hij gaat de landen laten zien op bases van de categorien. Ik laat de materialen zien op de bases van de categorien
- Obj count wordt gebruikt als schaal/value. Dit werkt voor de materialen apart, niet voor de cat. + material


``` javascript
#+ summary: Get titles materialen meest voorkomende
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?matrialLabel (COUNT(?matrialLabel) AS ?matrialCount) WHERE {
  ?cho dct:medium ?matrial .
  ?matrial skos:prefLabel ?matrialLabel .
 # ?matrial skos:broader ?matrialGlobal .
 # ?matrialGlobal skos:broader ?test .
 # ?test skos:prefLabel ?testNaam .
  
} 
GROUP BY ?matrialLabel
ORDER BY DESC(?matrialCount)
LIMIT 11
```

``` javascript
#+ summary: Get titles meestvoorkomende catogrieen
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?hoofdCategorie  ?matrialLabel (COUNT(?matrialLabel) AS ?matrialCount) WHERE {
  ?cho edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2802> .
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?hoofdCategorie .
  ?hoofdCategorie skos:prefLabel ?matrialLabel .
} 
GROUP BY ?matrialLabel ?hoofdCategorie
ORDER BY DESC(?matrialCount)
```

``` javascript
#+ summary: Get titles top tien materiaal van de eerste top categorie
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?matriaalName (COUNT(?matriaalName) AS ?matrialCount) WHERE {
  ?cho edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2641> .
  <https://hdl.handle.net/20.500.11840/termmaster2641> skos:prefLabel ?categorieLabel .
  ?cho dct:medium ?matriaal .
   ?matriaal skos:prefLabel ?matriaalName .
#  ?matriaal skos:prefLabel ?matriaalName .
  
} 
GROUP BY ?matriaalName
ORDER BY DESC(?matrialCount)
LIMIT 10
```

``` javascript
#+ summary: Get titles meest voorkomende landen van de eerste categorie
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?placeName (COUNT(?placeName) AS ?matrialCount) WHERE {
  ?cho edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2641> .
  <https://hdl.handle.net/20.500.11840/termmaster2641> skos:prefLabel ?categorieLabel .
  ?cho dct:spatial ?place .
  ?place skos:prefLabel ?placeName .
 # ?cho dct:medium ?matriaal .
 # ?matriaal skos:prefLabel ?matriaalName .
 # ?matriaal skos:prefLabel ?matriaalName .
  
} 
GROUP BY ?placeName
ORDER BY DESC(?matrialCount)
LIMIT 10
```

``` javascript
#+ summary: Get titles meest voorkomende landen van de eerste categorie
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?placeName (COUNT(?placeName) AS ?matrialCount) WHERE {
  ?cho edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2641> .
  <https://hdl.handle.net/20.500.11840/termmaster2641> skos:prefLabel ?categorieLabel .
  ?cho dct:spatial <https://hdl.handle.net/20.500.11840/termmaster2> .
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?place .
  ?place skos:prefLabel ?placeName .
 # ?cho dct:medium ?matriaal .
 # ?matriaal skos:prefLabel ?matriaalName .
 # ?matriaal skos:prefLabel ?matriaalName .
  
} 
GROUP BY ?placeName
ORDER BY DESC(?matrialCount)
LIMIT 10
```

Final solution

``` javascript
  # summary: Get titles meestvoorkomende catogrieen
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX dc: <http://purl.org/dc/elements/1.1/>
  PREFIX dct: <http://purl.org/dc/terms/>
  PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
  PREFIX edm: <http://www.europeana.eu/schemas/edm/>
  PREFIX foaf: <http://xmlns.com/foaf/0.1/>
  # tel aantallen per materiaal
  SELECT ?categoryLabel ?category (COUNT(?allChos) AS ?objCount) WHERE {
    ?cho edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2802> .
    <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?category .
    ?category skos:prefLabel ?categoryLabel .
    ?category skos:narrower* ?allChos .
  }
    
  GROUP BY ?categoryLabel ?category
  ORDER BY DESC(?objCount)
```

``` javascript
categoriesTermaster.forEach(category => {
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX dc: <http://purl.org/dc/elements/1.1/>
  PREFIX dct: <http://purl.org/dc/terms/>
  PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
  PREFIX edm: <http://www.europeana.eu/schemas/edm/>
  PREFIX foaf: <http://xmlns.com/foaf/0.1/>

  # tel aantallen per materiaal
  SELECT ?subcategorie ?materiaalLabel (COUNT(?cho) AS ?choCount) WHERE {
    # haal van een term in de thesaurus de subcategorieen op
    ${category.termmaster} skos:narrower* ?subcategorie .
    # haal de objecten van deze subcategorieen en het materiaal
    ?cho edm:isRelatedTo ?subcategorie .
    ?cho dct:medium ?materiaal .
    # haal het Label op van materiaal
    ?materiaal skos:prefLabel ?materiaalLabel .
  }

  GROUP BY ?subcategorie ?materiaalLabel
  ORDER BY DESC(?choCount)
  LIMIT 5
```


``` javascript
const fetchMaterialPerCategory = (querySrc, query, responseFn) => {
  fetch(`${querySrc}?query=${encodeURIComponent(query)}&format=json`)
    .then(res => res.json())
    .then(data => responseFn(data, outsideScope));
};
```