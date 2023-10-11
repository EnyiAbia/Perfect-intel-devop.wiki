If you want to know version of ubuntu in use  ARG Function

Log into any container

****docker exec -it "contid" bash

to unveil as you are inside container
root@ip-172-31-34-146:/home/ubuntu/dockerfile# docker exec -it d175e5eb5e82 bash
root@d175e5eb5e82:/# uname -a
Linux d175e5eb5e82 5.19.0-1025-aws #26~22.04.1-Ubuntu SMP Mon Apr 24 01:58:15 UTC 2023 x86_64 x86_64 x86_64 GNU/Linux
root@d175e5eb5e82:/#

****uname -a (to see the version of ubuntu as you are inside a container)
2nd method
: on dockerfile from root ubuntu user 

root@ip-172-31-34-146:/home/ubuntu# cd dockerfile
root@ip-172-31-34-146:/home/ubuntu/dockerfile# cat /etc/os-release

****cat /etc/os-release  : this command shows the version of the ubuntu you chosed.

*** (IMP)To chose a particular version depending on project demand or user we use ARGUMENT

here vi editor : vi dockerfile  
oot@ip-172-31-34-146:/home/ubuntu/dockerfile# cat dockerfile
ARG tag
FROM ubuntu:${tag}
LABEL maintainer="anozie"
RUN apt-get update -y
RUN apt-get install git -y
RUN useradd anozieE
USER anozie
EXPOSE 8080
above the tag can only come before FROM

once the change is made then command line can be used thus

ARG Function is used before FROM ONLY

*** Fomulae:   docker build -t tag --build-arg tag="23.04" .  THIS is the commit we will do to build the ARG tag we have done( to see the ubuntu version).

Assignment: readup
1. Onbuild
2. Stopsignal
3. Healthcheck
4. Shell

IMP: CMD and ENTRYPOI	i

CMD executes the command and also will execute the last command addendum but entrypoii doesnt honour addendum but the ist command

e.g
FROM ubuntu
LABEL maintainer="anozie"
RUN apt-get update -y
RUN apt-get install git -y
RUN useradd anozieE
USER anozie
EXPOSE 8080
CMD ls -l 

on saving this will spin up a container after we build

docker build -t cmd-test .

an image cmd-test will be built

here we spin up a container 

docker run cmd-test

now for 

docker run cmd-test pwd:  it will obey the pwd command and produce the app as the present working directory

but same on docker run entrypoii pwd will only show the command for entrypoii

*****Entrypoint and Cmd are used to run a command while we bring up a container
 diff is that CMD obeys any additional last added command while entrypoint doesnt allow last command spin up rather abinitio set command

FROM ubuntu
LABEL maintainer="anozie"
RUN apt-get update -y
RUN apt-get install git -y
RUN useradd anozieE
USER anozie
EXPOSE 8080
ENTRYPOINT ls -l




