## User to User relations

There are two user to user relations in our application:
1. Admin can create Driver's for the Shuttle service as well as edit their attributes.

Approach: 
* Go to [https://nushuttle.herokuapp.com/login](https://nushuttle.herokuapp.com/login)
* Enter the credentials { username: "admin", password: "admin"}
* Click the icon on the bottom left to visit the Driver's list
* Click on the "+" icon on the top right to add a Driver
* Enter the respective Driver's details
* You can see the new Driver added to the Driver's list 


2. A Driver can update the status of student in a particular ride like "Check In" when he displays his Northeastern id and marking him "No Show" when the student does not turn up on time.


## User to Domain relations
There are    user to domain relations in our application:
1. An Admin can create a Ride schedule for the students to be dropped off at their locations on particular time slot.
2. Admin can distribute rides among various drivers
3. Students can book a ride in a particular queue on the needed time slot
4. Students can drop the booked ride if they feel they can't make it on time
5. A Driver can check the students part of ride and find the shortest path for drop off locations

