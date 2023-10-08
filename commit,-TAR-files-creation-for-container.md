Docker Commands contd

**docker run -d -p 80:80 nginx: here if no nginx image already exists system pulls immediately
*****Docker Commit:  TO mirrow a container with all changes done already
   docker ps 
docker commit "contserial" : creates an image with unknown name.
docker images: lists the image with no name
****docker tag "image serial"nginx-custom
docker images: to see the renamed image nginx-custom

now create container
docker run -d "nginx-custom"
 this gives us the new container with all contents in it

docker ps
docker exec -it "new contserial" bash

ls
all in the old container exists.

******IIIMPPPP:: VALUE MOUNTING

******IMP:  TO copy files from container to machine vice versa

*** To ensure all in container is in machine also
:/app : this function , -v function
docker run -d -p 80:80 -v /home/ubuntu:/app nginx
docker ps
here log into the container

docker exec -it 'contserial" bash
ls
cd app
ls
echo 'this is from me" > docker.txt

TO CREATE AND START UP CONTAINER AT 6PM
docker create nginx: this brings up a container in idle mode

docker ps -a 

at 6pm

docker start "contid"

docker ps -a (will show you)

exit

on ls from home/ubuntu  docker.txt exists 

cat docker.txt

all saved in container exists also on home/ubuntu.

DOCKER.TAR(  to create a similar container from an existing one.

here 

**docker export "contid" > docker.tar

2nd: **docker import docker.tar

now images are created(new)

**docker images
Note: you can tag this image thus
docker tag "imageserial" nginx-special

here the image name will be nginx-special

** docker run -d "nginx_special"


this will create a container.

this container will have same files with host

history:  docker history nginx-special

NOTE:TAR FILE is created of  a container which on Export and import creates a new image that will be used for container creation

also tar file can be made of an existing image

**docker ps
** docker inspect "contid"
** docker inspect "imageid"

the inspect function gives us insight of the containers/images

stop: used in stopping container . graceful stop

docker kill contid: used as stop also but forcefull stop

docker rm containid

docker stop contid

docker start "contid"

you have to stop running container b4 removing it.

***docker events  : to see what happened in docker deamon.
