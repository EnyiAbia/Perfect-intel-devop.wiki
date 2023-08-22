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   this is key password for cloning into gitbash username :EnyiAbia


to setup cloning 
ist

from PRIVATE  repository thru HTTPS

1: go open AWS from an instance copy the SSH key(gotten from connect)

when you have gotten it

establish git

***cd ~/Downlaods

paste the ssh key from aws.

this will get us to ubuntu:

***sudo su

now at home ubuntu try cloning the code from GITBash enyi.ui.java(private)

this will demand for 

username:Enyiabia
password: saved key passed word gotten from developer settings

here you will get the code cloned.

to GET Cloning thru SSH



on root user 

go create ssh

key-gen

click enter-enter-enter

till you see keys to copy

go save it in SSH key settings and name it

now go and copy the code via SSH

you will now go to gitbash to clone it thru a folder created.

it will clone succesfully

      TO PUSH

make any changes on the repository then 

!
1.git status

note you want to make changes in a branch repo (main)

2. git checkout main
3. touch visitor.txt
4. git add .
5. git commit -m "gf"
from here it will display all changes you made

git push.  this will effect all in your github main repository.

Note when you are cloning a code you can add a new folder by 

adding the folder name at the end of the pasted code.

we can do ls -la to view all files including .git files with their permissions

la -a will show you all files 

note on any folder/directory :if you want to see the files with all permission in them : ls -l


*** when trying to clone large files 

we can incoporate TIME command

time git clone ********  this will reduce the duration it clones into your system


**** when you want to clone particular large respository with many branches and you want to clone only for a particular branch say (master branch)

time git clone --single-branch -b master https://github*************


To view sizes of folder
** du -sh :  to see sizes of folder
** du -sh (foldername) dus -sh Devops

to List all brances in a repository :
*** git branch -a : lists all branches in the repository
****git branch : shows you your working branch

****to create a branch out of the current branch using git branch 
/home/ubuntu/ginger/ui-java-app-demo# git branch feature/boadoc

*****V git branch feature/boadoc (feature/boadoc)


Note: to download last commit on all master branch of a large repository  and save in a folder enc commit

time git clone --single-branch -b master --depth 1 https://github************* .git enc-commit

TO see All that happened in a repopsitory

** git log : all happened

To see last events

**git log --oneline

***git checkout develop: switch branch to develop

****** V  using git checkout to create and move into that branch(tester)
root@ip-172-31-35-146:/home/ubuntu/ginger/ui-java-app-demo# git checkout -b tester
***git checkout -b tester
Switched to a new branch 'tester'
root@ip-172-31-35-146:/home/ubuntu/ginger/ui-java-app-demo# git branch
  develop
  feature/boadoc
  feature/henry
  main
* tester

****V Git remote -v ( this shows the working url , push and pull)

