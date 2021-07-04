Welcome to the GitTester wiki!


more .\.gitconfig       // show local config settings

ssh-keygen -t RSA       // Create SSH Key => (C:\Users\george/.ssh/id_rsa)
cat .\id_rsa.pub        // Copy public key.


*GitHub New Repository*
    git clone git@github.com:glyder/GitTester.git basic-git-tutorial-1

*mkdir basic-git-tutorial-2*
git init


REPOSITORY
===========

git remote add origin git@github.com:glyder/GitTester.git   // Setup REMOTE (give default 'origin' but can be anything)   

git remote -v       // List REMOTE fetch/push => origin  git@github.com:glyder/GitTester.git (fetch)

git remote add custom-origin git@github.com:glyder/GitTester.git  <- Origin -> custom-origin (can have multiple same)
git remote remove custom-origin             // Remove 


USING Git
===========
git status                  // Status of Branch (master), Commits, Untracked files

git add index.html          // Add file to STAGING (to be commited)

git commit -m "First file"  // Commit file to LOCAL REPOSITORY

git push origin master      // PUSH file to REMOTE REPOSITORY (git remote -v => get remote name branch)
                                                              (git branch -a => get local/remote branches)  



Branches
=========

git branch -r           // List REMOTE
git branch -a           // List LOCAL & REMOTE!

git branch -d test      // Remove LOCAL test branch 
    git branch -D test  // --delete --force (regardless merge status)

git push  origin --delete test              // Remove REMOTE test branch
    Q => delete remote/devs/JunitTest
    A => git push devs --delete JunitTest

*
3=> git checkout -b <name-your-branch> origin/<name-of-remote-branch>  // Make local copy of somebody else's branch to makes changes
    2=> git remote
    3=> git branch -a


Cloning Branch
================
    * click “Code” and copy the given URL i.e.
    => git clone 

CHECKOUT
=========

git checkout -b <name-your-branch> origin/<name-of-remote-branch>  // Make local copy of somebody else's branch to makes changes

git checkout -b feature/migration