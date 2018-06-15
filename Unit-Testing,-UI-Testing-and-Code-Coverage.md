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

## User Interface Testing (UI Testing)
