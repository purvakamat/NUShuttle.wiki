![Class Diagram](https://github.com/purvakamat/NUShuttle/blob/master/design/NUShuttle_Class_Diagram.png)
    
The project design consists of five main components Driver, Student, Admin, Ride and Queue Slot.

Student, Driver and Admin represent the three type of users of the application. Student is a Northeastern University student who will be queing up in the virtual queue for the shuttle. The Driver represents the Driver assigned to a shuttle.The Admin is an independent, supervising entity which is not directly dependent on any of the other entities but can edit Ride records and assign drivers to Rides. 

A Ride represents a shuttle scheduled at a speific departure time. Each ride stores a driver assigned to it and multiple queue slots, less than or equal to the seat count of the vehicle. A Queue slot represents a position in the virtual queue for the shuttle. Each queue stores the ride ID it is associated with, reference to the student who has requested to be added to the queue, a flag to indicate if the student has been notified, a flag to indicate if the student has arrived at the pick up location and a flag to indicate if the driver has checked the student in. 

The Ride can contain multiple instances of Queue Slots and so has a one-to-many relation with it. Each Ride will be assigned a single driver thus having a one-to-one relation. And, each Queue Slot can be booked by a single student, and so it has a one-to-one relation.