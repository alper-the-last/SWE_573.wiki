### Wikidata 

Wikidata is a free and collaborative database mainly formed to collect structured data.

The Wikidata mainly consists of items that represent a topic, object, or concept. Every **item **in the database is unique and identified with an identifier starting with the letter Q. Each item has a page and includes a label, description, and a number of aliases. 

**Statements **record the information available for an item in Wikidata. Statements allow items to be connected to each other creating a linked data structure. Statements detail items with property and value. Property defines the category of the data which is value. Every **property** in the database is unique and identified with an identifier starting with the letter P. Each property has a pre-defined data type that restricts what can be added as its value. For example, a property concerning "sibling" cannot have a number added to it. To better understand please view the image below:

![Statements](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ae/Datamodel_in_Wikidata.svg/1280px-Datamodel_in_Wikidata.svg.png)


### Wikidata Query Service (WDQS)

WDQS is an interface to query information from the database. WDQS utilizes the SPARQL language for users to formulate questions to retrieve information.

All information in Wikidata is stored in the form of triples. So, the query service tries to match the desired variable with actual values to display the result of each combination. These triples are property, item, and value. 

For query purposes, items are prefixed with `wd:`, and properties are prefixed with `wdt:`


*autocompletion: Ctrl+Space or Alt+Enter or Ctrl+Alt+Enter



```python

SELECT ?x ?xLabel 
WHERE 
{
# Finding different subclasses of elephants
# The question is : "x is a subclass of elephant"

 #variable    property         item
  ?x          wdt:P279         wd:Q7378.



  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
    
```
Result:

| **item**     | **itemLabel**     |
|:-----------:|:-----------|
| wd:Q133006	|Asian elephant|
| wd:Q223694	|war elephant|
| wd:Q3629117	|white elephant|
| wd:Q5036943	|Captive elephants|
| wd:Q6353542	|Kallana|

