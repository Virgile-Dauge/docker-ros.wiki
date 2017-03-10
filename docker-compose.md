##intro
Docker-compose allows to launch multiple services as containers. You will need to write a `docker-compose.yml`, then run a simple command :
```
docker-compose up
```

##docker-compose file example
```
version: '3'
services:
  master:
    image: virgiletn/docker-ros:kinetic-core
    container_name: master

  rviz:
    image: virgiletn/docker-ros:kinetic-rviz-intel
    container_name: rviz
    depends_on:
      - "master"
    environment:
        - "ROS_HOSTNAME=rviz"
        - "ROS_MASTER_URI=http://master:11311"
        - "DISPLAY"
    volumes:
        - /tmp/.X11-unix:/tmp/.X11-unix
    command:
        - rosrun rviz rviz
```
