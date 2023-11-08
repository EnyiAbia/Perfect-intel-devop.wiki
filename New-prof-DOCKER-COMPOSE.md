**Creating Multiple container Architecture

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
docker run -d --name prodserver -p 7070:8080 --link myjenkins:jenkins tomee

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