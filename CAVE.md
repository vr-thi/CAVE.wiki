# The CAVE

The CAVE is a cubic space for the projection of a three-dimensional illusion world. 

Four sides (front, bottom, right and left) are irradiated by two beams each, resulting in a 3D effect. Using 3D glasses creates the illusion that the object is in the middle of the room.

The structure is as follows

* Master-Computer:
    * Starts the Application (also on all Clients)
    * calculate the tracking data 
    * synchronized the clients
    * refreshed the clients

* Clients (Slave-Computer):
    * One Graphic-Card
    * Two Projectors
    * Blending between top and bottom part of the screen

![](https://raw.githubusercontent.com/thechosi/CAVE/master/documentation/images/home/cave1.png)