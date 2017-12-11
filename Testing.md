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

_4. A user views all domain objects related to the user: Student can see the queue associated with the ride as well as all the rides scheduled for the day
* Go to Login page and enter Student credentials
* Click on the "cog" on the right side of the header to view all the scheduled rides
* Student can see a list of four rides at one time and book a slot only in one queue
* Student can see number of slots available for four Queue's and book accordingly

_5. A user views all other users related to the user: Driver can see the Rides assigned as well as students associated with each ride for shortest path route.
* Go to Login Page and enter Driver credentials
* Driver will see the list of Rides in the dashboard
* Driver will select the Ride according to the time slot and will be displayed a list of students registered with the Ride
* Driver should click on "Check In" for every Student and mark "No Show" for the missing Students
* Driver will click on the button "Find Shortest Route" to find the shortest path across all drop off locations

_6. A user related to a domain object
* Go to Login page and enter Student credentials
* Click on the "cog" on the right side of the header to view all the scheduled rides
* Student can see a list of four rides at one time and book a slot only in one
* Student will click on the button "Add to Queue" for the particular slot
* Student will enter the drop off location in the input box and select the value from the list and check the presence of marker in the map
* Student should click on the "Confirm Drop Off Location" button to book the ride
* Student will see details of the Ride like Vehicle Number, Driver Name, Time Slot
* Student should be present at the pick up point and present the Husky card for the Driver to check in

_7. A domain object related to another domain object: A Queue slot can be reserved in a particular ride
* Go to login page and enter Student credentials
* Click on the "cog" on the right side of the header to view all the scheduled rides
* Click on the carousel to view the queue for each ride created by the admin
* Depending on the time slot required, click on the "Add to Queue", this reserves a Queue slot to the Ride as there can be multiple Queue slots associated with each Ride

_8. An admin creates a user: Admin creates Driver to assign to Ride.
* Go to login page and enter Admin credentials
* Click on the "Sun Glasses" icon on left side of the footer to view the Drivers in the system
* You can see the list of all Driver's
* Click on the "+" icon on the right side of the header to add a new Driver
* Enter all the Driver details to create a new User of type DRIVER
* Check the addition of new Driver in the Driver's list page after redirection

_9. An admin lists all users: Admin can view a list of all Drivers
* Go to login page and enter Admin credentials
* Click on the "Sun Glasses" icon on left side of the footer to view the Drivers in the system
* You can see the list of all Driver's
* You can add a new Driver as well as modify attributes of an existing Driver

_10. An admin edits/updates a particular user: Admin can edit some attributes of the Driver
* Go to login page and enter Admin credentials
* Click on the "Sun Glasses" icon on left side of the footer to view the Drivers in the system
* You can see the list of all Driver's
* Click on the "cog" icon associated with the Driver to be updated
* You can see all the fields associated with the Driver
* You can modify some of the attributes and click on "+" icon on the right hand side of the header

_11. An admin removes a user: Admin can delete a Driver
* Go to login page and enter Admin credentials
* Click on the "Sun Glasses" icon on left side of the footer to view the Drivers in the system
* You can see the list of all Driver's
* Click on the "cog" icon associated with the Driver to be deleted
* As soon as the Update Driver page opens click on the "Delete" button
* You will be redirected to the Driver list page with the deleted Driver absent from the Driver list
 




