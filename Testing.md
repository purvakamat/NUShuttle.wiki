Admin Role: {username: "admin", password: "admin"}
Role 1 Student: {username: "alice", password: "alice"}, {username: "charlie", password: "charlie"}
Role 2 Driver: {username: "bob", password: "bob"}, {username: "dan", password: "dan"}
Anonymous User: {No credentials required}

There are three API calls in the application:
1. Location API call to retrieve the Pick-Up information of the student
2. Location API call to retrieve the Drop-Off information of the student
3. Maps API call to get the shortest path of drop off locations of students

Login Page: [https://nushuttle.herokuapp.com/login](https://nushuttle.herokuapp.com/login)

_1. A user related to another user: Admin can assign Rides to Driver._
* Go to Login Page and enter the Admin credentials
* Chose a ride from the ride-list and add a Driver to the ride by selecting the Driver name from the available list
* Update the ride information and check the ride list for the same

_2. A user searches for list of domain objects that match a criteria: Student searches for his Drop Off address_
_* Go to Login Page and enter Student credentials_
* Book a Ride for the required time slot
* Search for your drop off location by entering the start of your address in the input box
* Select the address which matches your criteria

_3. A user views details of a particular domain object listed in the search results: Student finds the details of the drop off location in the map_
* Go to Login Page and enter Student credentials
* Book a Ride for the required time slot
* Search for your drop off location by entering the start of your address in the input box
* Student can see the details of drop off location on the map

_4. A user views all domain objects related to the user: Driver can see the Rides assigned as well as students associated with each ride for shortest path route.
* Go to Login Page and enter Driver credentials
* Driver will see the list of Rides in the dashboard
* Driver will select 




