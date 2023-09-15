what is Maven: this is a build, reporting tool used in java based projects and can also be used to manage projects in other programming languages like c# abd Ruby: it is a software, project management and reporting tool. it is a build tool for java applications.(for java only) which developers can use for developing applications

Def: Maven is - at its heart - a plugin execution framework; most work is done by plugins. However, with extensions it is possible to hook into Maven, e.g. to manipulate the lifecycle.

  For Java we will use Maven to build / maven is used for java based projects

maven can be used for release and distribution

IDE: integrated developement environment

marvin is used in building java codes.
VSC is an e.g of IDE.

marvin has lots of open source community(multiple users, very easy to use, perculiar and limited set of commands)

hello 

gav: groupid
artifacctid
version  :GAV

the group id will be the project we are embarking on
the artifactid will be the unit job functionality you want to carry out
version is assigned by you according to the steps taken . like version 1.0, 2.0

** Maven uses Convention over configuration(difference between maven and ANT)

maven has so many dependencies and plug ins available.
*** Installing maven

Note: get to ubuntu to start a machine and get to root ubuntu user

1.apt-get update

2.apt install maven ( on root sudo )

3.mvn -version ( this will show you the version you got installed) to verify maven version

after installing maven we have to clone into that maven repository which is : git clone https://github.com/DeekshithSN/Maven_Examples.git
note its a public repository that we do not need authentication. this repo was provided by Prof

on cloning we do ls to see the folder 'Maven_examples"  this is the project
root@ip-172-31-35-146:/home/ubuntu# ls
Maven_Examples  ginger  myprac  techview  ui-java-app-demo  workflow

root@ip-172-31-35-146:/home/ubuntu# cd Maven_Examples
root@ip-172-31-35-146:/home/ubuntu/Maven_Examples# ls
Ant_example  dependency_managment  sample_java
root@ip-172-31-35-146:/home/ubuntu/Maven_Examples#  ( we are interested in the project sample_java)
here we are working on sample_java so we cd to "sample-java'

we  moved on thus
root@ip-172-31-35-146:/home/ubuntu/Maven_Examples# cd sample_java

root@ip-172-31-35-146:/home/ubuntu/Maven_Examples/sample_java# ls
pom.xml  pom_eff.xml  src  target  (we will go into target)
root@ip-172-31-35-146:/home/ubuntu/Maven_Examples/sample_java#

sample_java is one of the project one of the developers have worked on. note this

we must have the pom.xml and others written their for this maven to funtion or build our codes>
developer has to follow the sequence to provide for (Maven_Examples/ sample-java/src/main/java)
source
main
java

Note : on cloning the repository into maven gitbash
i will be on sample_java  ls
  you will get 
pom.xml pom_eff.xml src target
on sample_java : mvn install 
folders target, site  e.t.c will be installed
  (this will install additional files) addition-1.0.jar classes generated-sources maven-archiver maven-status site)

here this additional is what we provide application server to run this application
what is 