The application provides both a a web API and web App and both server and client-side code. The app is built in node.js.

## Server-side
**borga-server.js** is where the application is launched and the openApi is setup.

**borga-router** is used to import and initialize common librarys both external and internal(like the web API and web APP) to the Application 

**borga-api-sec.yml** is used to define the web-api contract to be used with OpenAPI. This contract reflects the implementation for **borga-web-api.js**


**borga-web-api.js** defines the web api routes


**borga-web-site.js** defines the web APP routes

**both borga-web-api.js and borga-web-site.js** use the **borga-services.js** for any operation done by the application. borga-services.js has all the business logic.

**borga-services.js uses several other modules:**

borga-db.js to interact with the elastic DB

borga-games-data.js to interact with the boardgames atlas web-api

borga-data-mem.js - currently this  only used for testing services related to getting data from the boardgames atlas web-api, without actually sending data to it.

utils.test.js - unit tests mostly for the borga-services.js using the jest library

borga-api-tests.js - web api tests using the supertest library

## Client-side

The client interacts with the application via http requets. The components directly run by the client are:
**javascript and css files inside the public directory and handlebars files inside the views directory (after being parsed to html)**
