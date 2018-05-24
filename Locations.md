The following explains which tools were used to show the locations in our Web App

## API-Key
First of all we obtained an API-key from Google as a transitional solution for using the maps on our Locations site. You can obtain a key [here](https://accounts.google.com/signin/v2/identifier?service=cloudconsole&passive=1209600&osid=1&continue=https%3A%2F%2Fconsole.developers.google.com%2Fdcredirect&followup=https%3A%2F%2Fconsole.developers.google.com%2Fdcredirect&flowName=GlifWebSignIn&flowEntry=ServiceLogin). You need an google account for doing this step.

## Google Maps JavaScript API
Next thing to do is to activate the Google Maps JavaScript API Service
 
## Angular Google Maps
The next step is to bind them into Angular CLI. You'll need the library Angular Google Maps (AGM). To install them write the follwing command in the command shell: <br>
**npm install @agm/core -–save**

If you are encounting problems to run the program install this tools via command line too: <br>
**npm install rxjs@6 rxjs-compat@6 --save**

Here there is a little guide for the Angular Google Maps Integration of our project <br>
[Angular Google Maps (AGM)](https://angular-maps.com/guides/getting-started/#setting-up-angular-google-maps)