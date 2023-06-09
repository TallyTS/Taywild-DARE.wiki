### Overview
The `Partition System` is a level design tool used to split the DreamScape into different sections or partitions. These partitions all link together and can be visualized as 'rooms' or 'mini-levels'. Each Partition has a chunk size, a 1*1 chunk represents the size of screen space an orthographic camera of size 10 will occupy. A Partition also stores the settings of the desired camera behavior of that Partition, such as if the Camera should be fixed or follow the player as well as the zoom level of the camera. The `Partition Controller` has a boolean that enables the debug information on each Partition; the debug color of the partition is generated using its position in the world. 

![Partition System Editor](https://user-images.githubusercontent.com/38575320/218225045-851e552e-5102-4b13-9b56-3af9485df295.gif)

### Set-up
The `Partition System` requires the `Partition Controller` to be placed on a parent `GameObject` with each Partition as a child. Resetting the `Partition Controller` script in the editor will quickly reference each Partition, rather than the designer referencing each partition by hand.

### Behaviour
To determine when to transition to a new Partition each Partition generates a `Rect` that represents its bounds in screen space, if the player leaves the bounds of the current Partition then the new Partition is calculated using the Player's position. This approach negates the need for a designer to manually set triggers at the entrance and exit of every single Partition and dictate which Partitions they connect to, also allows Partitions to be resized or even moved during play. 

The `Camera Controller` automatically adopts the camera settings of the new Partition, utilizing the use of interpolation to make this transition smooth. Additionally, the Player's action inputs are temporarily locked for a few tenths of a second to allow most of the transition to take place.

If the Player manages to leave a Partition and not enter a new one they have fallen out of the world, this exception will be handled by teleporting the player into the last known Partition.
 
https://imgur.com/M7MJGLY
