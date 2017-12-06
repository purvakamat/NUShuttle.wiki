## Proof of Concept

For this project we are using two Google maps APIs
1. _Location Autocomplete API_   
This API will be used by students to select a drop off location for the shuttle.     
2. _DirectionService API_      
This API will be used by the app to calculate the optimum route between multiple drop off locations.     

We started off by testing the Google maps APIs and analysed if it provides the functionality that we need for the project.Here is a sample use of the API:    
https://nushuttle.herokuapp.com/apitest     
        
To use the API experiments you can follow the below instructions,     
1. _Location search API for Drop Off and Pick up_    
You can start typing any address in the search box and it will give you autocomplete suggestions for the location. You can then select an address from the suggestions and selecting it will cause a marker to be displayed on the map. The button associated with the Map will confirm the PickUp/DropOff address for the logged in user.    
2. _Optimum Route Finder_        
This tests the DirectionService API for finding the optimum route between multiple drop off locations. The origin and destination used by us are displayed on the map. Type some address in the search box, select one from the given suggestions and click the **Add Drop Point** button to add the address to the **Drop Points** list. After adding multiple drop points, you can click the **Find Shortest Route** button and this will display the optimum driving route between the selected drop points. The API shuffles the drop points to get the shortest and optimal route for the ride. The route is calculated taking the Origin as the start point and Destination as the endpoint.    
     
Also, to set up the structure of the application, we started by creating the client, server and data models for the login, register and dashboard components.We now have the entire flow ready where the students can create their profiles and login to the application. The prototype app is hosted on Heroku and is linked to mLabs for MongoDB. The hosted app can be viewed at:    
https://nushuttle.herokuapp.com/login