# Course List

To obtain the informations about the courses of each department we use the apis at the [NINE](https://nine.wi.hm.edu/) page for each faculty.

## Showing and displaying all courses in the app

To obtain the informations about each faculties we have to do a HTTP GET-Request at the NINE-Server. 
The response is a JSON-Object which will be saved in Observable with the Observable Library from Angular.

## Splitting up the observable array

After receiving the information, which is saved in the Observable array the next step is to split this one into several parts for each department.
This is realized with the help of ArrayList. In each ArrayList there are the courses for each department.

## Favorizing courses

By clicking at the heart-Button you can favorize courses which will be realized with a PUT-Request. After favorizing they will be sent to a local database of a local computer. 

## Sequence of the Request
[Course List Flow](https://drive.google.com/drive/folders/1jWIzHvFCLU0MlxJngaSqbzwhEIby0emq)