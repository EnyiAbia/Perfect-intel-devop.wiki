To Create personalized image: DOCKER file creation from ubuntu


create docker image : build command
"docker build -t run . " here image name is run

review Docker 4: dockerfile- build image-create container

docker 3 : very important. import, e.t.c

docker 5 : dockerfile creation and buld image

1.dockerfile creation

2.buld docker image 

3. spin up container

root@ip-172-31-36-28:/home/ubuntu/dockerfile# vi dockerfile  NOTE: when ec2 is created i installed 1.
1.docker.io
2. mkdir: dockerfile
3. cd/dockerfile
4. vi dockerfile
FROM ubuntu
RUN apt-get update -y
RUN apt-get install git -y
save: ctr:wq

on saving it next is to build: here i am choosing image name as "run"

root@ip-172-31-36-28:/home/ubuntu/dockerfile# docker build -t run .

from this you type "docker images"

root@ip-172-31-36-28:/home/ubuntu/dockerfile# docker images
root@ip-172-31-36-28:/home/ubuntu/dockerfile# docker run -d -it run bash  : this is command to create container where you are bulding dockerfile from ubuntu
root@ip-172-31-36-28:/home/ubuntu/dockerfile# docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED          STATUS          PORTS     NAMES
d488ccc7213d   run       "bash"    54 seconds ago   Up 53 seconds             confident_allen
root@ip-172-31-36-28:/home/ubuntu/dockerfile# docker exec -it d488ccc7213d  bash :  This is to go into the container

https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile(diff between entry point and entry point)

EXPOSE: this function is to identify to user the port docker image is built

ENV: this   when created in vi dockerfile : we must come to command line to build it: docker build -t env . this is used in setting environment variables.
COPY : this is to copy all docker files to a particular location cp . .

on the dockerfile directory 


Diff btw COPY AND ADD

Copy is a scenario where the file is in your machine and you want to copy it into a container,

ADD is when the file is somehwere in a remote location, you want to download it  onto your docker working environment/folder

WORKDIR: this is a function you set up in vi dockerfile: this will show thus work/app
here all beneath this instruction will all be listed in the /app directory.
