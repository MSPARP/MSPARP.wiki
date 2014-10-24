These instructions are for Bitbucket, but using Github should be fairly straightforward. You may need to look up how to do this properly if you're on a Windows machine as these instructions assume that you are using Linux or Mac OS.

Step 1 - Getting the git onto your machine so you can edit it

-if you go to the repo on bitbucket, you'll see an item that says "Clone" in the menu
-when you click "Clone" on bitbucket a popup will appear with this command: "git clone 

git@bitbucket.org:ownername/reponame.git" (e.g. git@bitbucket.org:charat/charat2)
-typing that into the command line will copy everything to your computer
-by default it puts it in a folder name after the repo

Step 2 - Setting up the git on your local machine and accessing it 

-switch to the folder by typing cd <name of repo> (e.g. cd msparp2 if the repo is named msparp2)
-"git status" tells you what's going on right now, what branch you're on and if you have any uncommitted changes
-check git status to make sure you're on the right branch
-if you haven't created a new branch, create new branch using git branch (name) (e.g. git branch twiggy)
-if you aren't on the right branch but have created it, use git checkout (name) to switch to the correct branch (e.g. git checkout twiggy)

Step 3 - Working on the files on your local machine 

-open your files to edit them
-mash keyboard until new and desirable code is written
-type git add -A to add all files to the commit list
-then do a git status to make sure all those files are in the log
-you can add files individually with git add (filename)
-now type git commit -m 'some words about what the work you just did'
(the -m stands for message)
-if you just type "git commit" it gives you a text editor which you can type the commit message in
-the first line is the title of the commit, and you can put other information on further lines if necessary
-in order to make things easier for the Lord High Branch Assimilator, make sure your commit messages are clear and concise (examples here: https://bitbucket.org/charat/charat2/commits/all)

Step 4 - Pushing files to the online git

-type the command “git push origin (name)” (e.g. git push origin twiggy)

Step 5 - Letting everyone know you did a thing

-go to issue tracker and let people know you completed your task by doing whatever you need to do in issue tracker to let people know that
-the Lord High Branch Assimilator will then add your branch to the main when the time is ready and then your code will be pushed to the server and all will be updated and well in the world

Step 6 - What next?

-do something else with your time
