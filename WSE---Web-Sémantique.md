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