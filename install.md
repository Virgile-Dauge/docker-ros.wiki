#Docker install
##Installing last version
You can find the official install tuto here :  
[https://docs.docker.com/engine/installation/linux/ubuntu/](https://docs.docker.com/engine/installation/linux/ubuntu/)  
##Post install steps (optionnal)
You may need to follow some post-install steps :  
[https://docs.docker.com/engine/installation/linux/linux-postinstall/](https://docs.docker.com/engine/installation/linux/linux-postinstall/)
#Docker-compose install
And also docker-compose, the tutorial is here :  
[https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

#Hardware acceleration (for gui apps)
##Intel
You need to install mesa utilities :
```
sudo apt-get install mesa-utils
```
For testing acceleration, just run
```
glxgears
```
If you can see the 3 gears spinning, everything is ok !
##Nvidia
You need to follow steps described on the [nvidia-docker github page](https://github.com/NVIDIA/nvidia-docker/wiki/Installation)
