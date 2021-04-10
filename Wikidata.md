

### Wikidata Query Service (WDQS)

WDQS is an interface to query information from the database. WDQS utilizes the SPARQL language for users to formulate questions to retrieve information.

All information in Wikidata is stored in the form of triples. So, the query service matches variables with desired actual values so that the resulting triples appear in the knowledge database, and returns one result for each combination of variables it finds.
Wikidata items and properties are assigned an identifier

```python
SELECT ?x ?xLabel
WHERE
{
# ?child  father   Bach
  ?x wdt:animal wd:Q276290.


  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]". }
    
}
```


