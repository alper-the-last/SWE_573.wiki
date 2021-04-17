# Scenario 1 Search

Leo Malfoy is a researcher for National Organization for Rare Disorders (NORD). Leo is trying to find new findings concerning the relationship between genetics and sickle cell disease. He wants the system to display articles specifically on sickle cell disease and does not want the system to search each word independently. As he wants to find documents regarding the relationship with genetics, the research wants to filter results to only display documents with genetics on the keywords. Additionally, he would like to sort the results according to the publish date from news to oldest.

**User:** Malfoy Leo

**Goal:** Search and find desired articles via a multi-word term search and specify a constraint on the keywords. 

**Preconditions:** The user has already logged in

**Actions:**

1. Leo adds sickle cell disease as a multi-word term to the search bar and hits the search button
2. The search results are listed by the system
3. Leo clicks the filter button to add a filter that will filter the results
4. Leo selects keyword option to filter
5. Leo inputs “genetics” and clicks the add button to filter the results
6. The system filters results according to added filter
7. Leo clicks the sort button
8. Leo selects “publish date” option and selects the “newest to oldest” option
9. The system sorts the results according to their date
10. Leo navigates through the documents and click on a result to view detailed information about the document
11. System changes to document page and displays detailed information about the selected document


**Acceptance Criteria:**
1. The results displayed are articles about sickle cell disease
2. The results displayed are articles that have at least 1 keyword and includes the keyword “genetic”
3. The results are correctly sorted by their published date


# Scenario 2 Add and edit a tag

Claudius Hadrian is a geneticist at UMC Utrecht. Claudius found a medical document about the relationship between sickle cell disease and genetics. The researcher wants to tag the document with necessary tags so that other users could find the related document easily. The researcher wants to tag the document with the tag for sickle cell disease. After adding the tag, the researcher decides to revise the description added to the tag.

**User:** Researcher

**Goal:** Tag the document with corresponding tags

**Preconditions: **
* User has already logged in
* User has search and found the document
* User is on the document page

**Actions:**

1. On the document page, the researcher clicks the “new tag” button
2. A new window popup is opened by the system
3. The researcher views two options in the window. Search by item code or label name
4. The researcher checks the label name option
5. The researcher inputs “sickle cell disease” and the system provides an autocomplete option below the input area.
6. The researcher selects the provided auto-complete which displays “sickle cell disease”
7. The researcher tries to complete the tag operation
8. The system displays an error message stating that “description must be filled”
9. User clicks the description area below the search areas to  input a description
10. User input a description regarding the tag operation
11. User clicks the “SAVE” button on the bottom right corner to tag the document with the necessary tag.
12. The system adds the tag to the document
13. The researcher clicks on the added tag in order to edit it
14. System opens the popup window regarding the “sickle cell disease” tag
15. User clicks on the “edit” button on the top right area of the window.
16. System enables editing
17. User clicks the description area and edits the description message
18. User clicks the “SAVE” button on the bottom right corner to tag the document with the necessary tag.
19. System saves the updated tag

**Acceptance Criteria:**
1. System saves the tag added by the user
2. System allows user to edit the tag

# Scenario 3 Search and follow another user

Minerva Youngblood is an intern med student who is interested in glaucoma. She does not know where to start. She wants to check the activity page to gain information from the activities of other users. Minerva tries to find other users that have searched for “glaucoma” previously and observe other searches and articles viewed by them.

**User:** Minerva Youngblood

**Goal:** Follow another user with similar interest and get notified when followed user has new activity
	
**Preconditions: **
* User has already logged in
* User is on the home page

**Actions:**

1. Minerva clicks the "users" button on the top right corner of the home page
2. System redirects the user to the "users" page
3. Minerva clicks on the “advanced options” below the search bar
4. System opens the advanced query options page.
5. Minerva clicks the filter button to add a filter that will filter the results
4. Minerva selects interests option to filter
5. Minerva inputs “glaucoma” and selects the add button to filter the results
6. The system filters results according to added filter
7. Minerva clicks the sort button
8. Minerva selects the “Last activity” option and selects the “newest to oldest” option
9. The system sorts the results according to their date
10. Minerva navigates through the users and click on a user to visit their profile page
11. Minerva clicks the follow button to follow the desired user.

**Acceptance Criteria:**
1. User can follow another user
2. User gets notified when followed user has new acticity
