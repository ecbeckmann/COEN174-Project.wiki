Changes to be made (with severity 1-5):

Be able to search all of the Foundation’s courses, not just foundations courses that have equivalents in the database (4) - Christine [DONE] - committed

When you resize the window, the text of “To find descriptions” is in an awkward location (3) - Christine [DONE] - committed 

When adding a course, you shouldn’t have to enter both course number and name for foundations courses, could be drop down menu (4) - Eric [DONE] - committed

Filter Drop Down menus based on other filters that have been set (3) - Eric [DONE] - committed

For foundations equivalents dropdown display all foundations equivalents, and no duplications due to misspellings (4) --> this will be fixed when we implement control for user inputs in the add.php page - Eric [DONE]

Export to CSV file (3)

First choice in dropdown be “all” instead of blank for clarity (2) - Christine [DONE] -committed

Live update of list by filters (2) - Eric [DONE]

Hide all database credentials in a config file (4) --> Christine [DONE] - committed 

Format all course entries, make everything all caps, course ID has space in it (3) - Eric [DONE]

Create 'clear' button for search form by linking back to index.php(2) - Christine

Alphabetize the schools dropdown menu (4) - Eric [DONE]

Filter the Course Name and Course Number with respect to each other (3)

Automatically capitalize all inputs (4) - Eric [DONE]

Displaying the names in the dropdowns still glitches when there are double spaces between words (3) - Eric  [FIXED]

Weird bug where if you pick a course but then pick a school that doesn't have that course it will reset the course name dropdown but won't reset the display (4) - Eric [FIXED]

"Discrete" is misspelled on add course (4) - Eric [FIXED]


**Comments from Mikael:**

The login page should have a "Back Home" button to bring you back to the main page (2) - Christine [DONE]

The "Back Home" button on the add courses page should go back to the main page and not just the previous page. (3) - Christine

The SCU Equivalent Name on the add courses page shouldn't be modifiable (4) - Eric [DONE]

When the dropdown filters are changed, we shouldn't reload the page do display all the courses again (4) - Eric [FIXED WITH LIVE UPDATING OF RESULTS]

We should change "Submit" to "Search" to make the function clearer (4) - Eric [NO LONGER NEEDED BECAUSE WE REMOVED SEARCH BUTTON]

We mispelled "Descriptions" on the main page (4) - Eric [DONE]

**Comments from Vishvesh**
1) I checked the source code of the page and I found "<!DOCTYPE HTML>...</html>" twice in a single page. That isn't proper. (I'm not sure what page he is talking about because I couldn't find it)

2) Never show your logic in frontend side.
For example:
function reload(form){...} and all

As you are using PHP, I would suggest you to use AJAX. No need for user to see URL changing. And if you are using database, it can expose database structure too.

3) Project concept is really good and much needed. And it is best if it can be implemented at University.