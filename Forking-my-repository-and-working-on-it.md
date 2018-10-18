* Please follow this guide [here](https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/)

### **WIKI UNDER CONSTRUCTION PLEASE IGNORE**
**1.** Create a github.com account.
**2.** From your github account search for my repository: karangoswamikenz/BasicStuff
**3.** Once you go here: press the fork button as below:

![fork button](https://i.imgur.com/U0qyFss.jpg)

**4.** You will see the repository forked like this in your account, in your repositories:

![forkedtree](https://i.imgur.com/lV2cZXh.png)

where `karangoswamiintel` is replaced by your username.

**5.** Now go to your local system git bash terminal and clone your repository to your local repo: for example:

* `$ git clone git@github.com:karangoswamiintel/BasicStuff.git`
* If you get a permission denied issue: go to this [wiki]

**6.** This will create your local repository in your folder BasicStuff on your local computer.

* `$ cd BasicStuff`

**7.** At this stage, you need to set up a new remote upstream that points to my original project so that you can grab any changes and bring them into your local copy

* Go to my [repository](https://github.com/karangoswamikenz/BasicStuff)
* Copy the git clone address: git@github.com:karangoswamikenz/BasicStuff.git
* `$  git remote add upstream git@github.com:karangoswamikenz/BasicStuff.git`

**8.** You now have two remotes for this project on disk:

* `origin` which points to your GitHub fork of the project (eg. karangoswamiintel/BasicStuff.git). You can read and write to this remote.
* `upstream` which points to the main project’s GitHub repository (eg. karangoswamikenz/BasicStuff.git). You can only read from this remote.
* To push the changes to my remote `upstream` you have to create a pull request. Details below.

**9.** Ideally you do your work on a branch: To do that follow step 2 from this [guide](https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/)

**10.** For now if you want to do work on master branch only: 


* `$ git checkout master`
* `$ git pull upstream master && git push origin master`
* Do some work and commit your changes to local repo:
* `$ git push origin master # push your changes up to your remote repo`
* Firstly we ensure we’re on the master branch. Then the git pull command will sync our local copy with the remote upstream project which is my project and the git push syncs local repo to your remote forked GitHub project.
Commit your changes and push the changes up to your local repo.

**11.** Create a pull request to make me pull changes from your github remote repository to my repository after reviewing the code. 

* Go to your repository page and click on the button `New pull request`.
* Here you will see your commits that are different from my remote upstream repository. 
* It will also show you merge conflicts if any or if your forked repository is outdated from mine. (in case new commits happened on my remote repository)
* Click on `create pull request` and it will show you details for the request. You can also add comments here:
![pullrequestimage](https://i.imgur.com/JRpIb9V.png)

* Now click the `Create pull request` button and it will appear on my repository for code review.

**12.** After code review is done, it gets merged to my repository and you can see your commits to the project.

* MERGED!
![merged!](https://i.imgur.com/kpPhzhA.jpg)

### **WIKI UNDER CONSTRUCTION ENDS. DRIVE NORMALLY!**

* If you get a permission denied issue: You need to add your ssh public key to your github account so your computer can be  authenticated to be able to access the code from your github account.

* How to do this? 
* First [create an ssh key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
* Then [add the SSH key to your github account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
