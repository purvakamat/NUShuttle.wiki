## NUShuttle
     
### Problem Description
Northeastern University has a shuttle service from dusk to dawn which can be availed by all students to get dropped to their homes within a 2 mile radius of the University. This service is called the RED EYE. The shuttle leaves from Snell Library every 20 minutes and students queue up in front of the library to catch the next shuttle. This becomes difficult when the weather conditions in Boston worsen and students have to wait in queue in the chilling winter. Also, the drivers of the van manually take down the addresses of the drop-off locations from the students and decide on the shortest route for the shuttle. Since this is manually calculated, it may not always be the shortest path and can cause delays.

### Proposed Solution
As part of our Web Development course, we plan to solve this problem by creating a virtual queue service which will allow students to queue up for the shuttle without having to physically stand in line. The students can sign up using their husky ID and add themselves to the queue. Each shuttle has a capacity of 10 seats and so the first 10 students in the queue will be notified 10 minutes before the shuttle arrives to get ready to leave and again 5 minutes before the shuttle as a second reminder. Once the student arrives at the Snell library to board the shuttle, they can check-in through our web app. The driver can view the list of students who have checked-in and let them into the van. The app will then show the driver the shortest route for drop-off using the address stored in the student's profile and guide the driver using maps.

### Domain Objects
* Reservation: Reserving a seat in NUPD shuttle for a specific slot
* Ride: This portrays the details of ride including the departure time, driver's name, vehicle's registration number, etc 
* Route: This is the shortest-route created by traversing the location of students travelling in shuttle

### Human Users
* Students: Students would be using this website to reserve a seat in shuttle
* Driver: Drivers would check-in the students and drop them at their location safely
* Shuttle-station: Shuttle-station would manage the rides of shuttle

### Goals to be accomplished
* Students: Can create/update/delete account, reserve a seat, view itinerary, view rides
* Driver: Can create/update account, notify and check-in students, create route
* Shuttle-station: Can monitor rides, notify drivers for dangers, check-in drivers