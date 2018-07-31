# Containers on the cluster

Many useful software tools have difficult-to-compile dependencies. A great way to solve this problem is to bundle the software and its dependencies into a **container**, which can be run directly. This is typically done using ``docker``.  Since we are using a computing cluster and don't have the privileges necessary to run ``docker``, we can download an image and convert it into a singularity image.

## Getting a docker image and converting to singularity

Docker images are available on dockerhub. You can choose any of these images and convert them to a singularity image by specifying their location on dockerhub. For example, there is a docker image of DSI Studio that we might want to run on the cluster. This program is very difficult to compile, so we can point singularity at this docker url and build a singularity image.

```shell
$ /share/apps/singularity/2.5.1/bin/singularity \
    build \
    dsi-studio-docker-latest.simg \
    docker://manishka/dsi-studio-docker:latest
```

## Running a singularity container

The previous section produces a file called ``dsi-studio-docker-latest.simg``. We can do lots of things with this image. We can enter the image and access a shell:

```shell
[mcieslak@chead DSI-Studio]$ /share/apps/singularity/2.5.1/bin/singularity shell dsi-studio-docker-latest.simg 
Singularity dsi-studio-docker-latest.simg:~> cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 8 (jessie)"
NAME="Debian GNU/Linux"
VERSION_ID="8"
VERSION="8 (jessie)"
ID=debian
HOME_URL="http://www.debian.org/"
SUPPORT_URL="http://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"

```
The line starting with ``Singularity`` is a bash shell inside the image. We can prove this by printing the contents of ``/etc/os-release``, which shows that this shell thinks it's in Debian. If we run a similar command outside of the container's shell, we can see we're back on Centos:

```shell
[mcieslak@chead ~]$ cat /etc/redhat-release 
CentOS release 6.9 (Final)
```

By specifying ``shell`` as the first argument to singularity, we drop into the interactive shell. In order to do anything useful, we need to access data on the host machine's file system. 