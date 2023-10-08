micro services/ monolytic  docker deployment modus

Monolytic: has all services encompassing in one code 

Micro services: each service with different code and unique existence which makes maintenance and operation fast and easy
costs more to run on human head counts but raises application fast and does not incre composit downtime due to failure of each service unlike prior
when docker is installed it creates the folowing below
 
1.client " commands
2.Docker host: docker deamon: the heart
3.registry: here images for the container is all here .

clew: docker is installed in a created VM (EC2) and can also be installed in our physical machines but will take nd slow down our machine hence reason to do in EC2.
 upon creating vm docker we connect into gitbash from where we install docker
apt-get update
type "docker" this will bring up the command to install docker.
upon installation succesfully done we start doing docker commands.
****docker ps :to view active running docker
*** docker ps -i : to view all docker both running and inactive
****docker ps -l : to view the latest docker created
*****docker start 1c08a7a0d0e4   : to start a container.
*****

 