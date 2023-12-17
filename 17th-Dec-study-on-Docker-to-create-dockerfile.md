ui
api gateway
backend


  IMPORTANT 

how to write docker file: a text file with simple instruction to build image

docker file instructions
docker image
docker container

dockerfile is automation of image creation

1.create file:dockerfile
here mkdir :dockerfile 

cd into docker file: Add instructions in dockerfile

step2 :now vi dockerfile: Add instructions in dockerfile

step3: Build dockerfile to create image
step 4: Run image to create container
step5: spin up container: docker exec -t Contid bash

now setup the conditions
1. FROM ubuntu

2. MAINTAINER raghav pal <automation.devops@gmail.com>
 

3. RUN apt-get update

4. CMD  ["echo", "Hello World...!
from my first docker image"]

echo shift+: wq

Note : If an entrypoint is added it can not be editable

Also

FROM: to pull base image

RUN: To execute commands (apt-get update)

CMD: To provide defaults for an executing container. this can be editable

ENTRYPOINT: To configure a container that will run as executable

WORKDIR: TO sets the working dirctory

COPY: To copy a directory from your local machine to the docker container

ADD: To copy files and folders from your local machine to docker containers

EXPOSE:Informs Docker that the container listens on the specified network ports at runtime

ENV: To set environment variable

(copy files from container to Machine(VALUE MOUNTING), CREATE CONTAINER, SPIN CONTAINER, TAG/RENAME IMAGE

(https://github.com/EnyiAbia/Perfect-intel-devop.git)

