To obtain the informations about the courses of each department we use the API's at the [NINE](https://nine.wi.hm.edu/) page for each faculty.

## Showing and displaying all courses in the app

To obtain the informations about each course we have to do a HTTP GET-Request at the NINE-Server. 
The response is a JSON-Object which will be saved in Observable with the Observable Library from Angular.

## Splitting up the observable object

After receiving the information, which is saved in the Observable object the next step is to split this one into several parts for each course.
This is realized with the help of Arrays. Each Array element represents one course.

## Course Description

With the updated NINE-API we could now obtain more informations about a course and put them in a dedicated description page. The following items from JSON-Object response will be displayed: 

* Course name as title
* Description (no value at the moment)
* Start date in [month date year time(AM/PM)] format
* Room
* Campus
* Lecturer 

Each course from courses- and favorites page is linked with its respective description. To make this possible we need the so-called parameterised routing from Angular that takes a course's unique ID (included in JSON attribute: id) and directs the user on the description page. 

A backend process then compares this passed unique ID from courses or favorites page to the unique IDs stored in description pages.

Note that these stored IDs and the displayed items on description are initialised directly on compile with GET-Request to avoid sync conflict. If a description is not initialised early, the passed unique ID will come before stored IDs of description page even arrive, resulting in a redirect to a 404 PageNotFound!

A button to go back to courses- or favorites page is also provided on this page, ensuring a breeze navigation :)

## Favorizing courses

By clicking at the heart-Button you can favorize courses which will be realized with a PUT-Request on a local server which saves user data. Later this local server will be replaced by the NINE-Server.

## Request to NINE Server
[Flow](https://drive.google.com/file/d/1Trd08ZC5kflIqs1CvCVcuB0wqMltk5WP/view?usp=sharing)