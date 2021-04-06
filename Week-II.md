## Resources
### [PubMed](https://pubmed.ncbi.nlm.nih.gov/)

PubMed is a free search engine mainly utilized to access health sciences and biomedical literature. 

### [NCBI Entrez](https://www.ncbi.nlm.nih.gov/books/NBK25500/#chapter1.Introduction)

Entrez is a cross-database text search and retrieval system consisting of PubMed and 38 other literature databases.
 
### [W3C Activity Stream 2.0](https://www.w3.org/TR/2017/REC-activitystreams-core-20170523/#introduction)

Activity Streams is a JSON syntax for describing activities of web applications and services.

## Requirements

| **No**    | **Description**     | **Requirement Type**    | 
|:-----------:|:-----------|:-----------:|
| 1           | System shall enable users to search medical documents from PubMed   |  Functional   | 
| 2           |  System shall display search results to the user|  Functional   | 
| 3           |  System shall enable users to select a paper from PubMed |  Functional   | 
| 4           |   System shall retrieve the paper (selected by the user) from PubMed|  Functional   | 
| 5           |  System shall retrieve entire paper information from PubMed (title, abstract, authors, and keywords)  | Functional    | 
| 6           |  System shall allow users to tag the retrieved paper with desired tags |  Functional     | 
| 7           |  System shall allow users edit and delete tags |  Functional     | 
| 8           |  System shall associate tags created by the user with the related Wikidata URL |   Functional  | 
| 9           |   System shall enable users to save their tagged paper|  Functional   | 
| 10           |  System shall store the paper title, authors, and added tags  |  Functional   | 
| 11          |   System shall enable users to search tagged paper.|   Functional  | 
| 12          |   System shall enable users to filter and sort tagged papers according to title, author and added tags|  Functional   | 
| 13          |   System shall bind multi-word terms before utilizing the search feature|  Functional   | 
| 14         |   System shall notify users of new activity| Functional    | 
| 15           |    |  | 

## Elicitation Questions

| **No**    | **Description**     | **Status**    | 
|:-----------:|:-----------|:-----------:|
| 1           | It is stated that the user will be able to create semantic tags. Does this mean that users should be able to create tags different from Wikidata tags   |  | 
| 2           |  Is it desired that the application automatically tags the paper with the corresponding tags. Will the user manually tag the paper themselves? |  | 
| 3           |   If so, when a user is tagging a paper, should the application provide auto-fill options to minimize errors?|  | 
| 4           |  Will there be a limitation on the number of tags a user can add to a paper  | | 
| 5           |  In the project description, it is mentioned that the paper should be associated with wikidata URL. Do we need this feature to observe instances of the tag or is there another purpose behind this request? |  | 
| 6           |  Is the mentioned application desired for computer use only or is it desired to be compatible with other devices such as mobile phones? |   | 
| 7           |   It is mentioned that  The W3C Activity Stream 2.0 will be utilized to inform users. Are notification limited to application notifications or other notification methods such as e-mail requested?|  | 
| 8           |  Are there any restrictions or stipulations on papers?  |  | 
| 9           |  Is the application desired solely as a web service?  |  | 
| 10           |    |  | 


## Effort Tracking
| **No**    | **Task**     | **Duration**    | **Type of Work** |
|:-----------:|:-----------|:-----------:|:-----------|  
| 1           |  Analyze project document          | 1 hr     | Research | 
| 2           | Check related applications  | 1.5 hr     |Research|
| 3           | Formulate requirements   | 1 hr     | Documentation |  
| 4          | Formulate elicitation questions   | 30 min     |Documentation | 
| 5          | Update Wiki   | 20 min     | Documentation |    
| -           | WEEK TOTAL   |  4 hr. 20 min    | - | 
