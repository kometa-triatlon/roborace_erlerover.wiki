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


# Putting it all together

The key component that holds all the above mentioned hardware together is the carrier framework. In my case it is build with the metal construction pieces like these: https://www.amazon.de/gp/product/B0009GV5AE/

The small size of the Auvidea carrier board allows it to mount both Jetson and Erle Brain next to each other. While Erle Brain is initially connected to the power module, RC receiver etc. by design, Jetson needs an extra effort to connect to other components. 

First, it needs a power. While purchasing the Erle rover, you can also buy an additional 11,1V Turnigy LiPo re-chargable battery (like [this](https://www.amazon.de/Lipolix-Turnigy-3000mAh-Fahrzeuge-Geräteakku/dp/B071JFF3F5/)). This battery fits perfectly for the Jetson (more precisely, for the Auvidea board), but requires some soldering 
between XT60 and DF13 connectors:

[[/images/jetson_power.jpg|Powering Jetson]]


Second, Erle brain and Jetson has to be connected directly and an ethernet connection is a perfect choice here:

[[/images/eb2jetson.jpg|Erle Brain to Jetson]]


The ZED camera is simply connected to the USB3 port of the Auvidea board. The only question here is how to mount the camera itself. I found the [ZED stand](https://grabcad.com/library/zed-stand-1) very useful here. The camera is attached to the stand using a 1/4" photographic screw (like [this](https://www.amazon.de/gp/product/B00IXD10BO/)). 

[[/images/zed_mount.jpg|ZED stand]]