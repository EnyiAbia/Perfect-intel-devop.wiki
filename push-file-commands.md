**on a setting branch say (main)**
$ git checkout -b viewer : this will create folder viewer from where we will push

Admin@DESKTOP-CTCU8DQ MINGW64 ~/gitpractice/workplace/ui-java-app-demo (viewer)
$ git status : this will unveil the status of your work from origin-staging-remote
note; make changes and create a file also

dmin@DESKTOP-CTCU8DQ MINGW64 ~/gitpractice/workplace/ui-java-app-demo (viewer)
$ touch intenship this creates a file "intenship"

dmin@DESKTOP-CTCU8DQ MINGW64 ~/gitpractice/workplace/ui-java-app-demo (viewer)
$ git add .  this moves your working to staging area

Admin@DESKTOP-CTCU8DQ MINGW64 ~/gitpractice/workplace/ui-java-app-demo (viewer)
$ git status  : this command again will show that you are in staging area
On branch viewer
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Dockerfile
        new file:   intenship
        modified:   test.md

Admin@DESKTOP-CTCU8DQ MINGW64 ~/gitpractice/workplace/ui-java-app-demo (viewer)
$ git commit -m "cleaup activity"  this will commit the changes with tag cleanup activity

Admin@DESKTOP-CTCU8DQ MINGW64 ~/gitpractice/workplace/ui-java-app-demo (viewer)  unveils all to be moved to remote
$ git commit -m "cleanup activity"
[viewer e6f6fa5] cleanup activity
 3 files changed, 5 insertions(+), 1 deletion(-)
 create mode 100644 intenship

Admin@DESKTOP-CTCU8DQ MINGW64 ~/gitpractice/workplace/ui-java-app-demo (viewer)
$ git push --set-upstream origin viewer  : this will push the created repository(viewer) from local to remote.

 # Note: git checkout -b viewer : this -b is used when you want to create a new branch and move inside it also)

after merge then you pull
thus
git checkout main ( this is to go back to that default/main branch where the code is so that you can pull)





