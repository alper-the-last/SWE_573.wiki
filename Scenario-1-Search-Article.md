# Scenario 1 Search

Leo Malfoy is a researcher for National Organization for Rare Disorders (NORD). Leo is trying to find new findings concerning the relationship between genetics and sickle cell disease. He wants the system to display articles specifically on sickle cell disease and does not want the system to search each word independently. As he wants to find documents regarding the relationship with genetics, the research will filter results to only display documents with genetics on the keywords. Additionally, he would like to sort the results according to the publication date from newest to oldest.

**User:** Malfoy Leo

**Goal:** Search and find desired articles via a multi-word term search and specify a constraint on the keywords. 

**Preconditions:** The user has already logged in

**Actions:**

1. Leo adds sickle cell disease as a multi-word term to the search bar and hits the search button.
2. The search results are listed by the system.
3. Leo clicks the filter button to add a filter that will filter the results.
4. Leo selects the keyword option to filter.
5. Leo inputs “genetics” and clicks the add button to filter the results.
6. The system filters results according to added filter.
7. Leo clicks the sort button.
8. Leo selects the “publication date” option and selects the “newest to oldest” option.
9. The system sorts the results according to their date.
10. Leo navigates through the documents and click on a result to view detailed information about the document.
11. System changes to document page and displays detailed information about the selected document.


**Acceptance Criteria:**
1. The results displayed are articles about sickle cell disease
2. The results displayed are articles that have at least 1 keyword and includes the keyword “genetic”
3. The results are correctly sorted by their publication date

**[Scenario 1 Mockup Screens](https://github.com/alper-the-last/SWE_573/wiki/Scenario-1-Mockups)**