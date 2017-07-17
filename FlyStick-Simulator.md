# General

For testing of the Jenga VR application, we introduce an Flystick Simulator. It's simulate the Flystick3 Interactions and can being controlled by the keyboard. 

# Keyboard keys and their functions

## Direction

| Key | Function |
|---|---|
| Y | Up |
| X | Down |
| W | Forward |
| S | Backward |
| A | Left |
| D | Right |

## Rotation

| Key | Function |
| --- | --- |
| U | rotationVector.x += rotationSpeed |
| J | rotationVector.x -= rotationSpeed |
| H | rotationVector.z += rotationSpeed |
| K | rotationVector.z -= rotationSpeed |
| N | rotationVector.y += rotationSpeed |
| M | rotationVector.y -= rotationSpeed |

# Script

The Script calls `Moving.cs` and can be found in the Scripts-Folder.