here you have changes you made but you arent ready to get them to the github so far

you keep or frozen it for now

**** git stash ( that will be after you have made your changes)

here when you do git status you will see all the changes you have done

then git stash(freeze and abandon )

you proceeded doing another thing as the afore work is in a memory

when you come back you type git stash list( to see the files fozened)

to get the frozen works

***git stash apply ( this command will bring up the frozen changes) this is same as "git unstash" to bring up the changes to editor


*** git diff  : this is used to show changes done between 2 commits

clew: you will have to expose all commits using
git log --oneline | HEAD -5

it exposes all the commits then you do

git diff "serial" "serial"