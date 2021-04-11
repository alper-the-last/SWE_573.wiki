# Examining Scientific Documents
## Swe 573: Project Briefing
### Project Description
Scientific documents embody knowledge across time, disciplines, and regions. Authors refer
to the same concepts with alternative terminology and have different styles of writing. It is
important to be able to extract information from repositories of documents to aggregate and
search information from various perspectives. This project concerns extracting information from
scientific documents in Medical Domain. These documents will be processed to identify domainspecific concepts such as those that relate to anatomy, disease, and patients.

Figure 1 shows a paper [1]. Here once can see significant terms such as amygdala (and,
importantly with the qualifier "left" amygdala), neurons, orbitofrontal cortex, parahippocampal
cortex, entorhinal cortex, hippocampus, animal, human, neurosurgical patients,
This application will enable users to search and tag scientific documents from PubMed.
The user will be able to create semantic tags, where articles will be associated with URL
from Wikidata. For example, an article selected from a query may be tagged with https://www.wikidata.org/wiki/Q276290 resource (see Figure 3).

Also, multi word terms must be carefully processed. For example, Figure 2 shows examples
that are not relevant to the search “left amygdala”.

The proof of concept will work on a large set of documents (title, abstract, authors, and
keywords) retrieved from PubMed. The Entrez [2] utilities offered to retrieve article information
will be used The W3C Activity Stream 2.0 [3] will be used to inform users of new activity.

### References
[1] F. Mormann, M. Bausch, S. Knieling, and I. Fried. Neurons in the human left amygdala
automatically encode subjective value irrespective of task. Cerebral Cortex, 29(1):265–272, 2019.<br>
[2] National Center for Biotechnology Information, U.S. National Library of Medicine. Entrez
programming utilities help [internet].<br>
[3] J. Snell and E. Prodromou. Activity streams 2.0. W3C recommendation, W3C, May 2017.
https://www.w3.org/TR/2017/REC-activitystreams-core-20170523/.
