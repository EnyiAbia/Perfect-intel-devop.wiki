cloud : this is on demand delivery of IT resources over the internet with pay as you go pricing.
  the provider has the site and the physical infrastructure. you will rather get all the services required as on demand services from the provider
 over the internet
1.agility
2.elasticity
3.pay as you go/cost savings
4.less latency
5. deploy globally in minutes

types of services 
iaas e.g java . you will setup/install the machine, install the software nd bring up the application
paas : this has already been setup 
saas: like email that has been built with its resources you just have an account nd operate. 

EC2: Elastic compute cloud
its iaas type: this here you are not investing physically. service by which we can create compute resources. we can attach security, security groups, emi functions. to install java you create compute ec2, install java application
AMD ID
Amazon machine image id

outbound: to where i can send 
inbound: to where i can receive request

Note: the EC 2( Elastic compute cloud) iaas type: 
 creation has steps for achieving the machine and all required installed into the EC2 e.g nginx, git, docker and you want to create version of it here we create AMI(amazon image instance)
  go to the action create image duplicate and name it. after it has loaded and working you will now proceed creating an instance that you will select my AMI and other steps of instance creation checked accordingly noting number of instances required
study or read up EC 2 instances types 

2nd friday duplicating ec2 using AMI
https://aws.amazon.com/ec2/instance-types/

on sudo su

apt-get update
apt-get install nginx

systemctl status nginx(this will show nginx running)

install also git

apt-get install git

now we want to bring up another machine with same configurations

to duplicate

check the instance then go to Action then go to  image and template - create image.
when its available.  copy the url nd clone in git.
tap git to see that git is running

NOTE ; AWS user can be created to access aws resources thru ui or  thru command line

To acces a user thru command line( use thru command line) create a user (from iam go to user then create user)

enter into the user then get to security credential then scroll down to create  Access key then it will ask what it is to be used for. here select "command line interface".confirm it then next


systemctl status nginx 

to see that nginx is actively running also

****how can you assign policies to say 50users" : create group, assign policies to it then assign any user into that group.
   
   

