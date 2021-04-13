## Requirements

 **No**    | **Topic**     |**Description**     | **Requirement Type**    | **Additional Description**    |
:-----------:|:-----------|:-----------|:-----------:|:-----------:|
1| PubMed |System shall enable users to search medical documents from PubMed via Entrez  |  Functional   | |
2| PubMed |System shall list and display search results to the user|  Functional   | |
3| PubMed |System shall enable users to select a medical document from search results |  Functional   | |
4| PubMed |System shall retrieve and display information (title, abstract, authors, keywords and PubMed link) about the selected (selected by the user) medical documents  |  Functional   | |
5| PubMed |System shall display title, author, date, keywords, tags and PubMed link for each search result|  Functional   ||
6| PubMed |System shall enable users to filter and sort medical documents according to title, author, date, keywords and tags|  Functional   | |
7| PubMed |System shall bind multi-word terms before utilizing the search feature|  Functional   | There shall be a difference between multi term search and single word based search.|
8|Tags|System shall retrieve statement information and URL from Wikidata and save this information as a tag with the items code and label |  Functional     ||
9|Tags|Users shall tag the retrieved paper with desired tags |  Functional     | |
10|Tags|System shall search tags by label and item code |||
11|Tags| System should proivde users with auto completion when searching tags|  Functional     ||
12|Tags| System should allow users to add a tag description when tagging a medical document.|  Functional     ||
13|Tags|Users should apply and request new tags if they are not currently available in Wikidata|  Functional     ||
14|Tags|System shall allow users to tag a medical document with multiple tags|   Functional  | |
15|Tags|System shall allow a user to edit and delete tags added by them|  Functional     | |
16|Tags|Users shall be able to report wrong tags added by other users.|  Functional     ||
17|Tags| System shall display the status of each added tag|  Functional     | Tags are color coded according to their status: regular for added tags which have not been report, verified for reported and evaluated as correct, reported for reported tags awaiting evaluation and deleted for reported and evaluated as incorrect|
18|Report| Users shall report wrong tags to the admin for evaluation |  Functional     | |
19|Report| System shall list reports made by users |  Functional     ||
20|Report| Admin shall review reports and made necessary corrections |  Functional     |  |
21|Activity Stream|System should enable users to favorite and list medical document|  Functional   | |
22|Activity Stream| System shall keep track of each user activity and create corresponding a log file|  Functional   |System will record medical documents tagged by the user, search done by the users, documents viewed by the user. |
23|Activity Stream|Users should view their previous activity history.|||
24|Activity Stream| System shall allow users to select their records to be kept private or shared publicaly with other users.|||
25|Activity Stream|Users shall be able to follow other users via a connection and access their activity stream| Functional    ||
26|Activity Stream|System shall keep a list of user's selected connections|||
27|Activity Stream|System shall notify users of new activity of their connection| Functional    |For public acvitity stream accounts|
28|Activity Stream|System should provide an option for users to be notified about activity via e-mail| Functional    |System will e-mail activity information to the registered e-mail address of users|
29|Activity Stream|System shall display activity of selected connections to the user in Activity Streams 2.0 format.| Functional    ||
30|Accounts|Potential users shall register for an account to access the web service| Functional    |Apply for an acount by providing: name, e-mail, occupation, reason for access|
31|Accounts|Admin shall validate user application and assign corresponding user level.|||
32|Accounts|System shall validate e-mail address of potential users| Functional    ||
33|Accounts|System shall have different accounts for each user type.|Non functional|User types are: vip, regular, visitor|
34|Accounts|System shall provide a profile page for each user|||
35|Infographics|System should provide search result comparison|||
36|Login|System shall mandate a user account for each user entering the database.| Functional    ||
37|Login|System shall validate creditentials of account prior to access.| Functional    ||
