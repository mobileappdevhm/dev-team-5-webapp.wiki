## Unit testing 
* All files at the project ending with ***.spec.ts**
* Travis CI runs the written tests automatically by syncing with github account
  - Command (**- ng test --karma in .travis.yml**)
* Testing manually
  - Command (**ng test**)

## Code Coverage
* For code coverage we used **[coveralls](https://coveralls.io/)**
  - It syncs, similar to Travis CI, automatically when pushing code to the repo and shows the percentage of the coverage
* Setting up coveralls for node js (things to do):
  - **npm install coveralls --save-dev**

## User Interface (UI) Testing 
* For UI Tests Angular uses an end-2-end testing Framework called **[Protractor](https://www.protractortest.org/#/)** <br>
* Install it with the command: <br> 
  **npm install protractor --save-dev**
* Make sure that Jasmine is installed like Karma for Unit Tests: <br>
  **npm install jasmine-spec-reporter --save-dev**
* Running e2e Tests 
  - on the console: <br> **ng e2e**
  - on a specified port with opening the browser to show activity of the test itself: <br>
    **ng e2e --port <port number>**