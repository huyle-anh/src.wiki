1. Install ROS Melodic on Ubuntu 18.04 Base
Refer: [http://wiki.ros.org/melodic/Installation/Ubuntu](http://wiki.ros.org/melodic/Installation/Ubuntu)
2. Use Cmake to install OpenCV 3.4.3
* Download package at: [https://github.com/opencv/opencv/releases/tag/3.4.3](https://github.com/opencv/opencv/releases/tag/3.4.3)
3. The libs should be install
```
sudo apt-get install libfontconfig1-dev libdbus-1-dev libfreetype6-dev libudev-dev libicu-dev libsqlite3-dev libxslt1-dev libssl-dev libasound2-dev libavcodec-dev libavformat-dev libswscale-dev libgles2-mesa-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-keysyms1-dev libxcb-xinerama0-dev libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler libopenblas-dev liblapack-dev libopenblas-dev liblapack-dev libgflags-dev libgoogle-glog-dev liblmdb-dev cmake cmake-gui gfortran liblapack-dev libblas-dev libatlas-base-dev libarpack2-dev libarpack++2-dev
sudo apt-get install -y build-essential cmake pkg-config \
libjpeg8-dev libtiff5-dev libjasper-dev libpng12-dev \
libavcodec-dev libavformat-dev libswscale-dev libv4l-dev \
libxvidcore-dev libx264-dev imagemagick \
libgtk-3-dev libatlas-base-dev gfortran
```

***
Issue:
```
Resource not found: rosbridge_server
 * /rosdistro: melodic                                                                                                                                        ROS path [0]=/opt/ros/melodic/share/ros
 * /rosversion: 1.14.3                                                                                                                                        ROS path [1]=/home0/ampsw/Downloads/cds/src
                                                                                                                                                              ROS path [2]=/opt/ros/melodic/share
NODES                                                                                                                                                         The traceback for the exception was written to the log file
```
-> Fixed: `sudo apt-get install ros-melodic-rosbridge-server`
```
root@ampsw:/home0/ampsw/Downloads/cds# rosrun lane_detect lane_detect _image_transport:=compressed
GStreamer: Error opening bin: unexpected reference "video" - ignoring
```
-> Fixed: Enable `WITH_GSTREAMER_0_10` on OPENCV use Cmake to check