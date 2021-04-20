## Requirements

|**No**|**Topic**|**Description**|**Requirement Type**|**Additional Description**|
|:-----------:|:-----------|:-----------|:-----------:|:-----------:|
|1|Search|System shall enable users to search medical articles from PubMed via Entrez|Functional||
|2|Search|System shall list and display search results to the user|Functional||
|3|Search|System shall display title, author, date, keywords, tags, and PubMed link for each search result|Functional||
|4|Search|System shall enable users to select a medical article from search results|Functional||
|5|Search|System shall redirect users to the article page when a result is selected (clicked).|Functional||
|6|Search|System shall enable users to filter and sort medical articles according to the title, author, date, keywords, and tags|Functional||
|7|Search|System shall allow users to confine search to desired areas|Functional|Users can utilize advance search options where the search could be confined to only abstract or keywords area of articles|
|8|Search|System shall allow multi-word search options |Functional|There shall be a difference between multi-term search and single word-based search.|
|9|Search|System shall record the search history of users to the activity log|Functional||
|10|Article Page|System shall have an article page |Functional||
|11|Article Page|System shall display detailed information (title, abstract, authors, keywords, tags, and PubMed link) about the related article|Functional||
|12|Article Page|System shall allow users to tag an article through the article page|Functional||
|13|Tags|System shall retrieve statement information and URL from Wikidata|Functional||
|14|Tags|System shall save retrieved information as a tag with the items code and label name of Wikidata|Functional||
|15|Tags|Users shall tag the retrieved paper with desired tags|Functional||
|16|Tags|System shall search tags by label name, item code|Functional||
|17|Tags|System should provide users with auto-completion when searching tags|Functional||
|18|Tags|System should allow users to add a tag description when tagging a medical article.|Functional||
|19|Tags|Users should apply and request new tags |Functional|if necessary tags are not currently available in Wikidata, users could request a tag from admin. |
|20|Tags|System shall allow users to tag a medical article with multiple tags|Functional||
|21|Tags|System shall allow a user to edit and delete tags added by them|Functional||
|22|Tags|Users should be able to report wrong tags added by other users.|Functional||
|23|Tags|System should display the status of each added tag|Functional|Tags are color-coded according to their status: regular for added tags which have not been reported, verified for reported and evaluated as correct, reported for reported tags awaiting evaluation and deleted for reported and evaluated as incorrect|
|24|Tags|System should cluster articles and auto-tag related articles|Functional|This feature will be implemented for the next release|
|25|Report|Users should report wrong tags to the admin for evaluation|Functional||
|26|Report|System should list reports made by users|Functional||
|27|Report|Admin should review reports and made necessary corrections|Functional||
|28|Activity Stream|System should enable users to favorite a medical article|Functional||
|29|Activity Stream|System should list favorite articles|Functional||
|30|Activity Stream|System shall keep track of each user activity and create a corresponding log file|Functional|System will record medical articles tagged by the user, search done by the users, articles viewed by the user.|
|31|Activity Stream|Users should view their previous activity history.|Functional||
|32|Activity Stream|System shall allow users to select their records to be kept private or shared publicly with other users.|Functional||
|33|Activity Stream|Users shall be able to follow other users via a connection and access their activity stream|Functional||
|34|Activity Stream|System shall comply with the related data protection laws| Nonfunctional ||
|35|Activity Stream|System shall keep a list of user's selected connections|Functional||
|36|Activity Stream|System shall notify users of new activity of their connection|Functional|For public activity stream accounts|
|37|Activity Stream|System should provide an option for users to be notified about the activity via e-mail|Functional|System will e-mail activity information to the registered e-mail address of users|
|38|Activity Stream|System shall display activity of selected connections to the user in Activity Streams 2.0 format.|Functional||
|39|Accounts|Visitor accounts shall be able to search and view articles|Functional|Visitors can search and view articles, tags, etc. |
|40|Accounts|Potential users shall register for an account to tag articles and view activity of other users |Functional|Apply for an account by providing: name, e-mail, occupation, interests, the reason for access|
|41|Accounts|System should have different accounts for each user type.| Nonfunctional |User types are admin, VIP, regular, visitor|
|42|Accounts|System shall limit the number of searches regular and visitor users could perform| Nonfunctional ||
|43|Accounts|Admin shall validate user application and assign corresponding user level.|Functional||
|44|Accounts|System shall validate e-mail address of potential users|Functional||
|45|Accounts|System shall provide a profile page for each user|Functional||
|46|Infographics|System should provide search result comparison|Functional||
|47|Infographics|System should provide an option to export information|Functional||
|48|Login|System shall mandate a user account for each user entering the database.|Functional||
|49|Login|System shall validate credentials of account prior to access.|Functional||
|50|Users Page|System shall have a users page|Functional||
|51|Users Page|System shall display user information (name, bio, occupation, interests, and activity) on the user page|Functional|Activity will be only visible for public accounts|
