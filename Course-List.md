To obtain the informations about the courses of each department we use the API's at the [NINE](https://nine.wi.hm.edu/) page for each faculty.

## Showing and displaying all courses in the app

To obtain the informations about each faculties we have to do a HTTP GET-Request at the NINE-Server. 
The response is a JSON-Object which will be saved in Observable with the Observable Library from Angular.

## Splitting up the observable object

After receiving the information, which is saved in the Observable object the next step is to split this one into several parts for each course.
This is realized with the help of Arrays. Each Array element represents one course.

## Favorizing courses

By clicking at the heart-Button you can favorize courses which will be realized with a PUT-Request on a local server which saves user data. After favorizing they will be sent to a local database of a local computer. 

## Sequence of the Request
[Sequence Diagram](https://drive.google.com/file/d/1IFaiJSASQBxsL8KKf2jkdGXwE-jKXrNn/view?usp=sharing)