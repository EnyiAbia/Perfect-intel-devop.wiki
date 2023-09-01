*** TO DEL Branch:  $ git branch -D sup  (here branch name is sup)

*** Cherry-pick
git cherry-pick e81f707
the way here is to create files in "netflix branch" run git log --oneline | HEAD -10 ( to see the commits with their respective id's then copy the id of the file you wish to pick into the branch you are effecting the change on say"main")

*** TO takeout a file from staging area after commiting back to local area
git rm --cached boa.txt(boa.txt is the file name)  Note: you will execute git add . to add all changes to staging area IST

after staging but not committed you will now remove the files you do not wish to commit. git rm --cached Dockerfile ( file name dockerfile)

*** git merge 
git merge netflix
(after creating files on netflix branch and you wish to merge it to main: after all creation on netflix branch then switch back to main and type 
"git merge netflix"

*** git diff  : this is used to show changes done between 2 commits

clew: you will have to expose all commits using
git log --oneline | HEAD -5

it exposes all the commits then you do

git diff "serial" "serial"


