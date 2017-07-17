**Interpupillary distance is the distance between the pupils of each eye.**

Our brain uses the differences between the pictures we see with each eye to perceive depth.
This means that we have to project two different pictures on each wall of the cave.
When the user wears the shutter glasses they will open only for one eye everytime, so the right eye sees the right picture and the left eye sees the left picture.

**How does this work in Unity?**

![](https://github.com/thechosi/CAVE/blob/master/documentation/images/Interpupillary%20distance/Cameras.jpg)

We simply add two cameras to the scene with a short distance between each other. This distance equals the interpupillary distance. Like that we get two pictures out of the scene, which then can be projected for the correct eye.

In our system we have 8 computers, with each rendering one picture for one eye. The config defines which camera the computer should use. In the implementation each computer only has one camera which gets moved slightly to the left or the right, depending on the config.

This logic happens in the script CAVE.InstatiateNode, which is attached to the NodeManager-GameObject.
When the script gets executed on the master, then the origin will be spawned. The origin contains the camera-holder and the camera itself. When the script gets executed on a slave, then the slave will search in all the gameobjects for the camera. When the camera is found, then it's turned according to the config, to show the correct wall and also moved slightly to the left or right. We currently use a value of 3 cm for moving the cameras which equals a interpupillary distance of 6 cm, which is around average of humans.