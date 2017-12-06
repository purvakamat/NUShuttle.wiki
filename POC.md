## Proof of Concept

For this project we are using two Google maps APIs
1. Location Autocomplete API
This API will be used by students to select a drop off location for the shuttle.
2. DirectionService API 
This API will be used by the app to calculate the optimum route between multiple drop off locations.

We started off by testing the Google maps APIs and analysed if it provides the functionality that we need for the project.Here is a sample use of the API:    
https://nushuttle.herokuapp.com/apitest

Also, to set up the structure of the application, we started by creating the client, server and datamodels for the login, register and dashboard components.We now have the entire flow ready where the students can create their profiles and login to the application. The prototype app is hosted on heroku and is linked to mLabs for mongoDb. The hosted app can be viewed at:    
https://nushuttle.herokuapp.com/login