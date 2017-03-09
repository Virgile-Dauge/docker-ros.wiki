The full-gui-intel image is designed to allow the use of all ros tools and librairies, including gui tools.

This image is quite heavy and should be used for debug/coding only.

It require [Intel Hardware acceleration](https://github.com/virgileTN/docker-ros/wiki/Install#intel) to be installed on your computer.

The simpliest way to launch it is the following :
```
docker run -it --rm \
                      --net foo \
                      --name full-gui-intel \
                      --env ROS_HOSTNAME=full-gui-intel \
                      --env ROS_MASTER_URI=http://master:11311 \
                      --volume=/tmp/.X11-unix:/tmp/.X11-unix \
                      --env="DISPLAY" \
                      virgiletn/docker-ros:kinetic-full-gui-intel
```

Options Details :
* the -it option allows visuals returns in console. (optionnal)
* the --rm option Automatically remove the container when it exits (optionnal)
* the --name option simply name, it's always a good idea to name containers (optionnal)
* See [network](https://github.com/virgileTN/docker-ros/wiki/network) for more details on how to use --net option.
