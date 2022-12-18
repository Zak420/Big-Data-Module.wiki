#  TP Linked Data et SparQL / TAOUIL Zakaria

### Base de données utilisée

La base de données sur laquelle les requêtes ont été lancées est [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page).

Le endpoint est : *https://query.wikidata.org/sparql*


## Requête 1

**Cette requête permettra de récupérer une liste de pays distincts et de leurs capitales, ainsi que les étiquettes des pays et des capitales, où les pays sont des États souverains et les capitales sont spécifiées dans Wikidata.**

### Dessin RDF de la requête
![RDF](https://user-images.githubusercontent.com/120563812/208321653-52b1d339-e7e7-47d8-84a7-5c358715dc7c.png)


### Code SparQL de la requête

```
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?country ?countryLabel ?capital ?capitalLabel
WHERE
{
  ?country wdt:P31 wd:Q3624078.    # Pays qui sont des instances de la classe "sovereign state" (wd:Q3624078)
  ?country wdt:P36 ?capital.       # Pays qui ont des capitales dans la base.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en"}
}
```

### Les 4 premiers résultats de la requête
![4 premières résultats](https://user-images.githubusercontent.com/120563812/208320182-32ff816d-2419-40cb-a602-32d9dff297f5.png)


