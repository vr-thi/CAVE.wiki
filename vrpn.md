# VRPN config

In order to integrate different tracking systems we use the [Virtual-Reality Peripheral Network (VRPN)](https://github.com/vrpn/vrpn/wiki). With the scripts of the [UnityVRPN](https://github.com/Laremere/unityVRPN) project it is possible to use VRPN inside Unity.

The VRPN server process must run in order to receive the VRPN packages inside Unity. In this project the server is configured to work with the [ART Dtrack2 tracking system](https://ar-tracking.com/products/software/dtrack2/).

In our Unity project it is necessary to set the channel and port of every tracked device (in our case the shutter glasses and the flystick). Per default the port is set to `5000` and the channels are `0` for the glasses and `4` for the flystick. In order to change these settings you need to configure the `Origin` prefab. Just select the children `CameraHolder` or `Flystick` of the `Origin` prefab and set the `Channel` value in the `Tracker settings` script on the desired value. 

If you want to change the port of the VRPN script you need to select the `NodeManager` in your scene and configure the `Hostename` in the `Tracker Host Settings` script of the child object `TrackerHostSettings`.