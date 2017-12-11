## User to User relations

There are **two** user to user relations in our application:
1. Admin can create Driver's for the Shuttle service as well as edit their attributes.

### Approach: 
* Go to [https://nushuttle.herokuapp.com/login](https://nushuttle.herokuapp.com/login)
* Enter the credentials { username: "admin", password: "admin"}
* Click the icon on the bottom left to visit the Driver's list
* Click on the "+" icon on the top right to add a Driver
* Enter the respective Driver's details
* You can see the new Driver added to the Driver's list 

2. A Driver can update the status of student in a particular ride like "Check In" when he displays his Northeastern id and marking him "No Show" when the student does not turn up on time.

### Approach: 
* Go to [https://nushuttle.herokuapp.com/login](https://nushuttle.herokuapp.com/login)
* Enter the credentials { username: "bob", password: "bob"}
* Driver will see the list of all the Rides assigned to him
* Click on the time slot for which the Driver wants to start the ride
* Driver will have a view of all the students registered with the ride and their respective drop off locations
* Driver can check in each student and once done can find the shortest path

## User to Domain relations
There are **three** main user to domain relations in our application:
1. An Admin can create a Ride schedule for the students to be dropped off at their locations on particular time slot.

### Approach:
* Go to [https://nushuttle.herokuapp.com/login](https://nushuttle.herokuapp.com/login)
* Enter the credentials { username: "admin", password: "admin"}
* Add the "+" icon at the top right position of the page
* Add a new Ride and assign the Driver from the list of available Driver's.

2. Admin can distribute rides among various drivers

### Approach:
* Go to [https://nushuttle.herokuapp.com/login](https://nushuttle.herokuapp.com/login)
* Enter the credentials { username: "admin", password: "admin"}
* Click on the "*" icon on any Ride to edit it
* Assign a Driver to the associated Ride

3. Students can book a ride in a particular queue on the needed time slot

### Approach:
* Go to [https://nushuttle.herokuapp.com/login](https://nushuttle.herokuapp.com/login)
* Enter the credentials { username: "purva", password: "purva"}
* Select the Ride time slot according to your schedule
* Enter the drop off location in the "Text Box" and after selecting it from the list, cross check the marker on the map
* A slot will be booked for the user for that particular Ride
* If the option present in "View My Ride", please drop off that ride and repeat the same process


