# PESC CDS EdExchange Project Information for Developers (Git/GitHub)

* Git/GitHub
* Adding .gitignore File
* Common Development Commands
* Pushing To Your Fork

## Git/GitHub
Git is software for keeping track of development changes to a project. In order for multiple developers to contribute to this project, Git should be used. GitHub is a web site/web service that can help facilitate the organization of project development, but the underlying software is Git.

The general flow of developing an existing project with Git is to; fork the repository, pull the remote forked repo to your local development environment, make changes, commit changes, push the local development repo back up to the remote repo, then do a pull request to the main project repository.

You will need a GitHub account in order to have a forked repo and do a pull request.

There are 2 branches on the main repository, master and develop. Our work should be done on the develop branch and when we have a stable, release-able project then we should have a "release" branch. The master branch contains all the document resources for the meetings, so I'm thinking we shouldn't merge any development into that branch. Here is a good source for info on Git branches for development: [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)

So once you have a forked repo you will use this command from a directory on your local machine:

`git clone -b develop https://github.com/<user name>/cdsWebserver.git`

If you wan't to grab the source code without forking

`git clone -b develop https://github.com/pescCDS/cdsWebserver.git`


## Adding .gitignore File
Once you have the source code in a local project directory you are most likely going to import the project into Eclipse. Once you do that, Eclipse will create some folders and files in the root project directory. You will want Git to ignore these files along with the target directory that maven will create when you build. To tell Git to ignore these files and directories add a .gitignore file at the project directory root.

From the command (unix/mac) or Git Bash (windows)

`touch .gitignore`

Now edit that file in a text editor and add these lines:

.gitignore

.classpath

.project

.settings/

target/


## Common Development Commands
Here are some common Git commands you will use during development.

Creating a new feature branch

`git checkout -b myfeature develop`

Committing changes on feature branch

`git commit -a -m "some work was done ..."`

Incorporating a finished feature on develop, then delete it

`git checkout develop`

`git merge --no-ff myfeature`

`git branch -d myfeature`


## Pushing To Your Fork
Once you are ready to have your completed development merged into the main project's develop branch you will want to push your completed work to your remote fork, then issue a pull request.

Push local develop branch to your remote fork

`git push origin develop`

A pull request is done on the GitHub project site. Refer to GitHub's documentation on how to do that.
