The rviz-intel image is designed to allow rviz visualisation tool easy use.
It require [Intel Hardware acceleration](https://github.com/virgileTN/docker-ros/wiki/Install#intel) to be installed on your computer.
The simpliest way to launch it is the following :
```
docker run -it --rm \
                      --net foo \
                      --name rviz \
                      --env ROS_HOSTNAME=rviz \
                      --env ROS_MASTER_URI=http://master:11311 \
                      --volume=/tmp/.X11-unix:/tmp/.X11-unix \
                      --env="DISPLAY" \
                      virgiletn/docker-ros:kinetic-rviz-intel
```
Please see [Launch options page](https://github.com/virgileTN/docker-ros/wiki/launch-options) for more details on options.
