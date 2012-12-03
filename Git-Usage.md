# Git Usage

ROMS uses github (you probably spotted that already) to host the source code. Github uses a version control system called [Git](http://git-scm.com/).

There are lots of tools and tutorials available for Git.

## Using Git With Netbeans

### Setting up the project

The Git netbeans plugin should already be installed. If it is not, go to menu: `Tools->Plugins->Available Plugins` and select it.

Get a local copy of the ROMS. From the menu: `Team->Git->Clone`

1. First step - Remote repository
Repository URL: `https://github.com/RBC1B/ROMS.git` . Set the user/Password as per your github account, if you set one up. Click next.
1. Next step - remote branches. Select the the only remote branch: master, then click next
1. Next step - destination directory. Unless you have changed where your project gets saved locally, this
should all be fine. Click next.
1. Open the project.


### Using Git when changing code

The normal steps of usage are:

1. Project menu: `git->remote->pull`. Accept the remote (github) url and the master branch. Your local copy of the code should now match the shared code on github. You should do a remote pull regularly to make sure you pick up other peoples changes.
1. Make your fantastic changes
1. Project menu: `git->commit`. Enter the message, check the files to be committed is correct.

At this point the changes are stored in your local repository. Steps 1 to 3 can be repeated if you are not ready to share your code. Pulling and merging other changes regularly will make your life easier.

Once you are happy to share your code, under Project menu: `git->remote->push`. Accept the remote (github) url and the master branch. You should be able to see your changes on github, e.g. see https://github.com/RBC1B/ROMS/commits/master

## Using Git with Eclipse

 The first step is to install the Git plug-on. To do this, go to Help-> Install New Software ->  Work with:: http://download.eclipse.org/egit/updates -> Click Add -> Name: RBCAttendanceApp Location:http://download.eclipse.org/egit/updates -> Select All -> Click Next -> Download the plug-in

The next step is to pull the Project from github.
 File -> Import -> Git -> URI -> URI: https://github.com/rs146/RBCAttendanceApp.git -> Enter Git log-in details -> Click Next -> Choose Android Application Project -> Click Next -> Application Name : RBCAttendanceApp -> Finish
