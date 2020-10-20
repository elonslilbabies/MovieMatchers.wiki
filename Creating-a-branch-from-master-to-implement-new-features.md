# Why should I make a branch?

On a small scale project, pushing and committing freely is not uncommon, but as the code base continues to grow; things will get messy and **will** break. I will walk you through creating a branch from the master branch to ensure that we do not corrupt our running code with a mysterious bug.

### Clone the repository
* Go to https://github.com/elonslilbabies/MovieMatchers/tree/master and click on the green "Code" button.
  * Copy the "HTTPS" link
  * Open terminal (command line) and `cd` into the directory where you want the MovieMatchers folder
  * Type `git clone <link>` (git clone https://github.com/elonslilbabies/MovieMatchers.git) and press enter.

### Make sure your master branch is up to date
* If you already cloned the repository, run a `git branch` and verify you are on the "master" branch
  * After confirming being on master branch, run `git pull` to get your master branch up to date

### Create your new branch
* Ask yourself these questions:
  * Why am I creating a new branch?
  * What feature will be created on this branch that will later be implemented in the master?
* Based off of your answers to those questions, run `git checkout -b <your intials/your branch name>` (ex. NH/CSS-Refactor)
* Push the Branch to the Remote with `git push -u origin <your intials/your branch name>` (ex. git push -u origin NH/CSS-Refactor)



## Now you're done!

Be aware of what branch you are currently on AT ALL TIMES. Double check before you push changes to your branch and make sure you are on the right one. Be cautious, and ask for help when you are ever hesitant!