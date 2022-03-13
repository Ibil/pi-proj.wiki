## Requirements

### Environment Variable 
Setup the variable"BOARDGAMEATLAS_KEY" with the id for boardgameatlas



### Elastic DB needs 2 indexes : 
"users" and "groups". Run the following requests to setup elastic after it is running:

Delete http://localhost:9200/groups

Delete http://localhost:9200/users

PUT http://localhost:9200/users

PUT http://localhost:9200/groups

## run
node .\borga-server.js

Web API @ http://localhost:3000/

openAPI @ http://localhost:3000/api-docs

wWeb APP @ http://localhost:3000/app



## tests
npm test -i

run in band flag see @ https://jestjs.io/docs/cli#--runinband

### Testing the App with test data: 
call http://localhost:3000/api-docs/#/default/put_test_initialize and use the following credentials on the app and API:

username: Test

password: gamboa

token: 8ab8dd96-4c74-4c91-be3d-f8011d92f1ff

## Deployed APP:
https://borga-g5.herokuapp.com/app