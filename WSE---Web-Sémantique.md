# Projet de module
## Ressources
[DBPedia SPARQL Builder](http://dbpedia.org/snorql/)

## Requêtes PSARQL

`SELECT ?name ?population WHERE {`
    `?x a yago:EuropeanCountries .`
    `?x dbpprop:commonName ?name .`
  
    `OPTIONAL{`
         `?x dbpedia-owl:populationTotal ?population`
    `}`
`}`