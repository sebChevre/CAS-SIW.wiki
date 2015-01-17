# Projet de module
## Ressources
* [DBPedia SPARQL Builder](http://dbpedia.org/snorql/)
* [W3C Reference](http://www.w3.org/TR/sparql11-query/#func-bound)

## Requêtes PSARQL

```
SELECT ?name ?population ?pop_est WHERE {
  ?x a yago:EuropeanCountries .
  ?x dbpprop:commonName ?name .
  
  OPTIONAL{
      ?x dbpprop:populationCensus ?pop_est .
      ?x dbpedia-owl:populationTotal ?population 
    
  }
}
```

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX : <http://dbpedia.org/resource/>
PREFIX dbpedia2: <http://dbpedia.org/property/>
PREFIX dbpedia: <http://dbpedia.org/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT DISTINCT ?name ?population  WHERE {
  ?x a yago:EuropeanCountries .
  ?x dbpprop:commonName ?name .
  
  OPTIONAL{?x dbpprop:populationDensityKm ?density } 
  OPTIONAL{?x dbpprop:areaKm ?area}
  OPTIONAL{?x dbpedia-owl:populationTotal ?populationTotal }
  OPTIONAL{?x dbpprop:populationCensus ?popRecense }
  OPTIONAL{?x dbpprop:frTotalPopulationEstimate ?popEstimation }
  
  BIND(
    IF(bound(?populationTotal), 
      ?populationTotal, 
      IF(bound(?popRecense),
        ?popRecense,
        IF(bound(?popEstimation),
          ?popEstimation,
          xsd:integer(?density * ?area))
        )
      )
  as ?population)
}
```

```
SELECT DISTINCT ?name ?population ?populationTotal ?popRecense ?popEstimation ?area ?density WHERE {
  ?x a yago:EuropeanCountries .
  ?x dbpprop:commonName ?name .

  OPTIONAL{?x dbpprop:populationDensityKm ?density } 
  OPTIONAL{?x dbpprop:areaKm ?area}
  OPTIONAL{?x dbpedia-owl:populationTotal ?populationTotal }
  OPTIONAL{?x dbpprop:populationCensus ?popRecense }
  OPTIONAL{?x dbpprop:frTotalPopulationEstimate ?popEstimation }

  BIND(
    IF(bound(?populationTotal), 
      ?populationTotal, 
      IF(bound(?popRecense),
        ?popRecense,
        IF(bound(?popEstimation),
          ?popEstimation,
          IF(bound(?area),
            xsd:integer(?density * ?area), 
            0
          )
           
        )
      )
    )
  as ?population)
}
```

```
PREFIX db: <http://dbpedia.org/resource/>
PREFIX onto: <http://dbpedia.org/ontology/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX : <http://dbpedia.org/resource/>
PREFIX dbpedia2: <http://dbpedia.org/property/>
PREFIX dbpedia: <http://dbpedia.org/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT DISTINCT *
WHERE {
   ?city onto:country db:Switzerland .
   ?city rdf:type dbpedia-owl:Settlement .
    ?city rdfs:label ?label .
    ?city dbpedia-owl:abstract ?abstract .
    ?city dbpprop:population ?pop .
    OPTIONAL{?city dbpprop:website ?website}
    
  FILTER ( lang(?abstract) = 'fr' && lang(?label) = 'fr')
}
```