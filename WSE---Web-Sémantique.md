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
SELECT ?name ?population ?pop_est ?pop_est2 ?area ?density WHERE {
  ?x a yago:EuropeanCountries .
  ?x dbpprop:commonName ?name .

  OPTIONAL{
      ?x dbpprop:populationCensus ?pop_est 
  }
  OPTIONAL{
      ?x dbpedia-owl:populationTotal ?population 
  }OPTIONAL{
      ?x dbpprop:frTotalPopulationEstimate ?pop_est2
  }OPTIONAL{
      ?x dbpedia-owl:PopulatedPlace ?area
  }
  

}
```