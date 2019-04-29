To use this package you need:
### 1. ROS installation<br>
This package is tested on [Kinetic Kame](http://wiki.ros.org/kinetic/Installation/Ubuntu).<br>
### 2. UP kernel
Just follow [this guide](https://wiki.up-community.org/Ubuntu#Install_Ubuntu_kernel_4.15.0_for_UP_from_PPA_on_Ubuntu_16.04), it enables **upboard ppa**.
### 3. UP board extras and permissions
Install **upboard-extras** and setup permissions following [this steps](https://wiki.up-community.org/Ubuntu#Enable_the_HAT_functionality_from_userspace_2).
### 4. MRAA
Install **MRAA** libraries, so open a terminal:<br>
`sudo add-apt-repository ppa:mraa/mraa`<br>
`sudo apt-get update`<br>
`sudo apt-get install mraa-tools mraa-examples libmraa1 libmraa-dev libupm-dev libupm1 upm-examples`<br>
`sudo apt-get install python-mraa python3-mraa node-mraa libmraa-java`<br>

### Note
This package should work on ROS Melodic on Ubuntu 18.04, too.