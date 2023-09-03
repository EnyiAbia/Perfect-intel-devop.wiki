Migrating from Github to Gitlab

1/ What is Github: this is an scm tool where multiplr developers can push their changes and aids collaboration

here customer desires to use GITLAB as scm tool
here you have to push from GITHUB to GITLAB( codes and product request or all branches and all be moved to GITHUB)
Her all informations of GITHUB cant all get to gitlab

You are able to import git repository into Gitlab bcos authentication succeeded.

 a situation wheere it doesnt work and you want to get infos into Gitlab also: option --bare comes into place

o to gitbash

git cole --bare "url code coppied via httsp"

it will come up with .git files

Note : to ist practice moving repo from github to gitlab : the vscode gitbash is also used

1: the clone : git clone "url code"
2. now change file to the folder name/repo name you created that you are pushing

3. then you do ls to see all the files in the repo you cloned. hooks e.t.c
4. now mirrow "git push --morrow "url of the project name you created on blank space in gitlab" this will write all the scripts

Enyi will practie
1. importing into my gitlab
2. --bare
-- mirrow

git conflicts comes when multiple developers are changing same files and same lines. : here there must be concensus agreement by call as to which change will be adopted before merge request will be done.

on aggreement you can now git add .

git merge -m "gff"

then git push

Note: If you have files added but you do not wish to push to remote repository 

you will have to go to vs code on the working repository create gitignore file then in commit put the name of the file you want to put in gitignore mode.

this will aid us to proceed without commits files in gitignore file

Merging stategy: in a working environment each repository will ha a master branch from where developer branches are created. each developer will creatw branch features where changes and modifications be made from where pull request will be raised, collaborations and review done b4 its merged into develop.
  from develop code is released into develope environment where testing will be done b4 sending code to production.
  alternately the codes from develop is sent to master branch forthnightly from where it goes to production.