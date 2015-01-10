# Projet de module
## Ressources
[DBPedia SPARQL Builder](http://dbpedia.org/snorql/)

## Requêtes PSARQL
 
`> SELECT ?name ?population ?pop_est WHERE {`
`>   ?x a yago:EuropeanCountries .`
`>   ?x dbpprop:commonName ?name .`
`>   `
`>   OPTIONAL{`
`>       ?x dbpprop:populationCensus ?pop_est .`
`>       ?x dbpedia-owl:populationTotal ?population `
`>       `
`>   }`
`> }`