## Initial setup

The preparation of Erle Brain 3 (EB3) and the Jetson TX2 module is very similar to the one described under the NVIDIA RedTail project:
* [Erle Rover Setup](https://github.com/NVIDIA-Jetson/redtail/wiki/Erle-Rover-Setup)
* [Jetson Setup](https://github.com/NVIDIA-Jetson/redtail/wiki/Jetson-Setup)

Basically, the EB3 setup should be left unchanged. We use the existing EB3 software to act as the controller: ROS master node is running there providing us with the MAVROS proxy to the motor controllers. But hr I found [this script](https://github.com/NVIDIA-Jetson/redtail/blob/alexeyk/rover/ros/scripts/jetson_ros_install.sh) very useful for the initial Jetson setup.

### Auvidea J120 patch
Before starting with the Jetson, it is highly recommended to patch the Auvidea board to make it work properly with USB. See [this issue](https://github.com/NVIDIA-Jetson/redtail/issues/34) for more details.

### MAVROS version
The next step would be to install JetPack and ROS at the Jetson. Installation of the pre-compiled ROS packages via aptitude is absolutely fine. You just have to [downgrade the MAVROS package](http://forum.erlerobotics.com/t/questions-about-updating-mavros-and-apm/3624/17?u=kometa-triatlon) to make it communicate properly with an older version installed on the EB3 (in my case it was 0.18.3).

### Caffe
As the current behavioral cloning model implemented with [Caffe](http://caffe.berkeleyvision.org/), this framework also has to be installed on Jetson as well. 

### ZED SDK
Stereolabs provide a wonderful SDK for many platforms including Jetson TX2: https://www.stereolabs.com/developers/release/latest/. What is even cooler, they have developed the [ROS wrapper](https://docs.stereolabs.com/integrations/ros/getting-started/), which makes it pretty easy to incorporate the camera into our ROS-based system.

