A Docker image is a lightweight, stand-alone, executable package that contains everything needed to run a piece of software, including the code, a runtime, system tools, libraries, and settings. 

Docker images are created from a set of instructions called a Dockerfile, which specifies the environment and dependencies required for an application


process Isolation: the process of removal of dependency as applications running as docker containers thru the docker engine

get.docker.com: this will show you the commands to follow to install docker
1.
hub.docker.com: registry with all docker images

(learn wordpress)
Note;
1. To pull a docker image
* docker pull "imagename"
2. To search for a docker image
 docker search "imagename"
3 To upload a docker image
docker push "imagename"
4. To delete a docker image

docker rmi "imagename"
5. To get detailed info about a docker image

docker image inspect "imagename"
6. To create a docker image from a customized docker container
docker commit containerid/imagename

7. To create a docker image from a dockerfile

docker build -t imagename



8. To delete all docker image

docker system prun -af

9. To convert a docker image into a tarfile

docker save "imagename" "tarfilename"
10.To reconvert the "tarfile" back to a docker image

   docker image load tarfil


Docker Run commands

--name This is used to give some name to the container
-it    This is used to open interactive terminal in the container
-d     This will run the container in detached mode i.e it will run logs in the background
-e     This is used to pass environment variables to the container
-v     This is used to mount an external device or directory as a volume to preserve the data
--volumes This is used to share volumes between multiple containers 
-p       This is usef for port mapping it will link the container port with the hostport e.g
          -p 8080:80 Here 80 is the container port(internal port) and 8080 is the hostport (external port)
-P(cap)      This is used for automatic port mapping , here the container port will be mapped with a hostport that is greater than 30000
-rm     This is used to delete a container on exit
--link  This is used to setup a multi container architecture
--network  This is used to run a container on specific networks

To create a container:

docker run -d --name webinar nginx( this will create container webiner but run logs in background)

docker run --name webinar nginx ( this will create container webinar with printing logs)
docker run nginx ( this will create container on a default set auto generated name)

-P (capital P)  this command is used where you dont know the port to map an image say "httpd"

docker run -d --name webserver -P httpd   (here you named the image webserver running in daemon mode on a port unspecified but greater than 3000)

***(tomcat runs on port 8080)
docker run -d --name appserver -p 9090:8080 tomee
NOTE: we can create containers out of OS like centos, ubuntu e.t.c . on interactive mode it goes into the container immediately on creation
  docker run -it --name u1 ubuntu
docker run -it --name cl centos(container out of OS)

To DELETE/REMOVE  CONTAINER

1. you have to stop a running container ist: docker container stop "contid"
2. docker container rm "contid"   this removes the container
TO BY PASS ENVIRONMENT VARIABLE: MYSQL
 docker run -d -it --name sqldb -e MYSQL_ROOT_PASSWORD=devops mysql
(note -e is used here as we need to set or bypass an environment variable also the command MYSQL_ROOT_PASSWORD=devops

must be set. here i chosed password as devops

if without this and go on normal mode of setup for mysql it will creat and will exit also

***Creating Multiple container Architecture

1. Using --Link option( no more in use . deprecated. it is a docker run command option)obsolete, one option to setup multi container architecture


2. docker compose
3. Docker networking

4 Python Scripts
5.Ansible Playbooks

Scenarion 1: creating 2 containers busybox and get them linked

docker run -d --name c1 -it busybox
docker run --name c2 -it --link c1:mybusybox  busybox
ping c1

to delete the containers docker rm -f $(docker ps -aq)


NoW TO LINK @ CONTAINERS(MYSQL and WORDPRESS PHP)

Here working on environment variables where a developer will have to create  a wordpress software that will be linked
 to MYSQL to aid the users work be stored in SQL

docker run -d --name mydba -e MYSQL_ROOT_PASSWD=devops mysql:5
                   
now to see that mydb is created : docker container ps

step 2 : create wordpress container nd link with mydb
docker run -d --name mywordpress1 -p 8888:80 --link mydba:mysql wordpress

you will see that the container will communicate 

***** IMP: deleting of containers and cleaning of space

docker rm -f $(docker ps -aq)  (to delete all running containers)
docker system prune -af ( this is to reclaim spaces )
docker volume prune -f ( space claim)

docker run --name myjenkins -d -p 5050:8080 jenkins/jenkins
step2: creating tomcast containers from image name tomee

docker run -d --name qaserver -p 6060:8080 --link myjenkins:jenkins tomee
here tomee is the image
stp3: raise another tomcat container to link with jenkins also 
docker run -d --name rodserver -p 7070:8080 --link myjenkins:jenkins tomee

LAMP Architecture
L:Linux
A:Apache (image httpd)
m:Mysql (image mysql)
p:php(application for creating different websites)image : php:7.2-apache

now we already know we are working in linux environment hence we have to create 3 containers MYSQL from mysql image, we create apache from httpd image and lastly we create php from wordpress image

create mysql- create apache link to mysql, create php link to mysql and link to apache
ist step: docker run --name mydb -d -e MYSQL_ROOT_PASSWORD=devops mysql

2nd step: docker run -d --name apache -p 9999:80 --link mydb:mysql httpd

3rd step: docker run -d --name php -p 80:80 --link mydb:mysql --link apache:httpd php:7.2-apachedocker 
 finally run a check to verify if php is linked to apache and mysql: docker inspect php and trace the link