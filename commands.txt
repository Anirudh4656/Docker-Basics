---Steps to download docker in Ec2---
  1)Login with ec2 instance 
  2)run sudo apt-get update
  3)sudo apt-get install docker.io
=================================================================================================
    --d detach 
---some basics commands and errors
* docker images --to see images presnt in local 
* docker image rm <image-name> to delete image
* docker ps -a --->see all docker contianer
* docker pull <image-name>--to pull image form docker hub to local machine
* docker start/stop <container-name> --to start,stop conatiner
* docker rm <conatiner-name> to delete container
* docker attach <conatiner-name> to go inside container
* docker build -t <image-name> .  ---> t is tag name and dot is current directory
===============================================================================================
# While doing docker ps if we get permission error than add current user to usergroup of docker
  sudo usermod -aG docker $USER
  than do refresh using command ----> newgroup docker
===========================================================================================
    

