The core image is designed to be lighweight as possible, and to be used as roscore.

The simpliest way to launch is the following (the network foo must be created first see [network](https://github.com/virgileTN/docker-ros/wiki/network) ):
```
docker run -it \
            --rm \
            --net foo \
            --name master \
            virgiletn/docker-ros:kinetic-core
```
the -it option allows visuals returns in console.
the --rm option Automatically remove the container when it exits
the --name option is optionnal, thus it's always a good idea to name containers
See [network](https://github.com/virgileTN/docker-ros/wiki/network) for more details on how to use --net option.
