what  kind of architecture have you created in your working environment

1.connect an aws instance ist
2. sudo su
3.clean your workspace : docker rm -f $(docker ps -aq) docker system prune -af, docker volume prune -f

client want to make sure software runs in multiple browsers and os combinations. this means we have to setup 800vms to ensure this setup is used in this testing.

SAUCELABS is used in testing cross browser, cross testing . Selenium programme is used in performing this testing. we are checking how we can automate this testings using docker. 

docker has limitations with windows based applications say 600

selenium tester is creating selenium programmes is TESTER ONUS
he creates hubs with multiple browser and OS
say 1; linux on mf, 2: mac on safari, 3: windows on Google chrome

our concern is how to automate this process using docker containers

solu:

note we said the tester will setup the HUB that will entail multiple software nd os.

so since a hub is created we have to select selenium hub image for this setup: go to hu.docker.com and search for selenium. you will see a selenium hub image

1; docker run -d --name hub -p 4444:4444 selenium/hub( selenium/hub is the image, selenium runs at 4444 port, container name hub)
2. docker run -d --name chrome -p 5901:5900 --link hub:selenium selenium/node-chrome-debug( image selenium/node-chrome-debug  and container name as chrome)
3. docker run -d --name firefox -p 5902:5900 --link hub:selenium selenium/node-firefox-debug

now we have created 2 containers with browser and os (firefox nd chrome. both are unlike ubuntu with 
command line interface but has graphical user interface hence vnc viewer has to be downloaded) vnc default passwd is "secret"

key:
docker rm -f $(docker ps -aq)  (to delete all running containers)
docker system prune -af ( delete images this is to reclaim spaces )
docker volume prune -f ( space claim)
