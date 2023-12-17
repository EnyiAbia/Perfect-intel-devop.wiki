micro services/ monolytic  docker deployment modus

Monolytic: has all services encompassing in one code 

Micro services: each service with different code and unique existence which makes maintenance and operation fast and easy
costs more to run on human head counts but raises application fast and does not incre composit downtime due to failure of each service unlike prior
when docker is installed it creates the folowing below
 
1.client " commands
2.Docker host: docker deamon: the heart
3.reistry: here images for the container is all here .

clew: docker in installed in a created VM (EC2) and can also be installed in our physical machines but will take nd slow down our machine hence reason to do in EC2.
 upon creating vm docker we connect into gitbash from where we install docker
apt-get update
type "docker" this will bring up the command to install docker.
upon installation succesfully done we start doing docker commands.

Docker Commands contd

**docker run -d -p 80:80 nginx: (this function creates container with image nginx establishing at port 80:80)here if no nginx image already exists system pulls immediately
( 
root@ip-172-31-34-146:/home/ubuntu# docker commit 939fbbfcf907
sha256:d1aa8788f8938fc3df10845b9de104032bc57f547f26640fb55e6f1d5ca80613
root@ip-172-31-34-146:/home/ubuntu# docker images
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
<none>       <none>    d1aa8788f893   8 seconds ago   187MB)




*****Docker Commit:  TO mirrow a container with all changes done already
   docker ps 
docker commit "contserial" : creates an image with unknown name.
docker images: lists the image with no name
****docker tag "image serial"nginx-custom
docker images: to see the renamed image nginx-custom

***  Now create container
docker run -d "nginx-custom"
 this gives us the new container with all contents in it

docker ps
docker exec -it "new contserial" bash

ls
all in the old container exists.

******IIIMPPPP:: VALUE MOUNTING

to copy files from container to machine vice versa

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
docker export "contid" > docker.tar

2nd: **-----
now images are created(new)

**docker images
Note: you can tag this image thus
IMAGE TAG****  docker tag "imageserial" nginx-special (root@ip-172-31-34-146:/home/ubuntu# docker tag d1aa8788f893 nginx-custom)

here the image name will be nginx-special

** docker run -d "nginx_special"


this will create a container.

this container will have same files with host
(Docker Commit is like mirrowing a container  by using commit to raise another un-named image and hence re-naming an image by tagging it and use the new image to spin up container from the image nginx-custom)

history:  docker history nginx-special

**docker ps
** docker inspect "contid"
** docker inspect "imageid"

the inspect function gives us insight of the containers/images

***docker stop: used in stopping container . graceful stop

***docker kill contid: used as stop also but forcefull stop

***docker rm containid

***docker stop contid

***docker start "contid"

you have to stop running container b4 removing it.

***docker events  : to see what happened in docker deamon.




