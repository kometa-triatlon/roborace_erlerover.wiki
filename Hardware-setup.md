# List of parts

### Erle rover chassis

http://erlerobotics.com/blog/erle-rover/
[[/images/erle_chassis.png|Erle Rover]]


### Erle Brain 3

https://erlerobotics.com/blog/product/erle-brain-3/

A Linux-based embedded computer based on Raspberry Pi with full support for ROS (the Robot Operating System) that integrated the sensors, power electronics and abstractions necessary to easily create autonomous vehicles.

[[/images/eb3.png|Erle Brain 3]]


### NVIDIA Jetson TX2 

https://developer.nvidia.com/embedded/buy/jetson-tx2

While Erle Brain is used to run the ROS master node and pass control signals to the motor and servo controllers, Jetson serves as the main computational node that runs neural network inference. Thanks to its powerful hardware and USB 3.0, Jetson is able to process HD images from ZED camera in real-time.

[[/images/jetsontx2.png|NVIDIA Jetson TX2]]



### Custom carrier board: Auvidea J120

https://auvidea.com/j120/

The native development board of Jetson is fairly large. The Auvidea J120 carrier board has the same credit card size as the Jetson. It makes it possible to fit both Erle brain and Jetson nicely next to each other. 

[[/images/auvideaj120.png|Auvidea J120]]



### ZED stereo camera
https://www.stereolabs.com/zed/

ZED is a stereo camera (allowing depth sensing) that is able to capture 720p at 60 FPS and has 110 degrees FOV. Stereolabs provides also a [[ROS wrapper|https://github.com/stereolabs/zed-ros-wrapper]] which makes it perfect choice for our project.

[[/images/zedcam.png|ZED camera]]
