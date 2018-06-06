To obtain the informations about the courses of each department we use the API's at the [NINE](https://nine.wi.hm.edu/) page for each faculty.

## Showing and displaying all courses in the app

To obtain the informations about each course we have to do a HTTP GET-Request at the NINE-Server. 
The response is a JSON-Object which will be saved in Observable with the Observable Library from Angular.

## Splitting up the observable object

After receiving the information, which is saved in the Observable object the next step is to split this one into several parts for each course.
This is realized with the help of Arrays. Each Array element represents one course.

## Course Description

## Favorizing courses

By clicking at the heart-Button you can favorize courses which will be realized with a PUT-Request on a local server which saves user data. Later this local server will be replaced by the NINE-Server.

## Sequence of the Request
[Sequence Diagram](https://drive.google.com/file/d/1Trd08ZC5kflIqs1CvCVcuB0wqMltk5WP/view?usp=sharing)