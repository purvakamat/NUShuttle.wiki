## Proof of Concept

For this project we are using two Google maps APIs
1. _Location Autocomplete API _   
This API will be used by students to select a drop off location for the shuttle.     
2. _DirectionService API_      
This API will be used by the app to calculate the optimum route between multiple drop off locations.     

We started off by testing the Google maps APIs and analysed if it provides the functionality that we need for the project.Here is a sample use of the API:    
https://nushuttle.herokuapp.com/apitest     
        
To use the API experiments you can follow the below instructions,     
1. _Location search API for Drop Off and Pick up_    
You can start typing any address in the search box and it will give you autocomplete suggestions for the location. You can then select an address from the suggestions and press the button below the map to confirm the address and a marker will be displayed on the map at the selected location.     
2. _Optimum Route Finder_        
This tests the DirectionService API for finding the optimum route between multiple drop off locations. The origin and destination used by us is displayed above the map. Type some address in the search box, select one from the given suggestions and click the **Add Drop Point** button to add the address to the **Drop Points** list. After adding multiple drop points, you can click the **Find Shortest Route** button and this will display the optimum driving route between the selected drop points. The API shuffles the drop points to get the shortest and optimal route for the ride. Tho route is calculated taking the Origin as the start point and Destination as the end point.    
     
Also, to set up the structure of the application, we started by creating the client, server and datamodels for the login, register and dashboard components.We now have the entire flow ready where the students can create their profiles and login to the application. The prototype app is hosted on heroku and is linked to mLabs for mongoDb. The hosted app can be viewed at:    
https://nushuttle.herokuapp.com/login