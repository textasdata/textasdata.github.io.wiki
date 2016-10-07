If you have already been a contributor and care to make additional posts, the one thing you need to do before you start: Make your forked repository up-to-date. If our blog has been modified, added more contents etc since the last time you have contributed, you need to have your forked repository also includes these updates. There are two ways to do that.

## Simple method: delete your forked repository and fork our repository again

This is essentially to repeat the same process after deleting the previous fork. Go to the Settings page of your previous fork, and click `Delete this repository` at the bottom of the page.

## A bit complicated method: Add a remote repository and pull the update of the original repository

Another way to do it is to pull the updates of the original repository in your local repository. In order to do so, you first add the original repository as a remote repository:
```
cd /root_folder_of/your/local/repository
git add remote theoriginal https://github.com/textasdata/textasdata.github.io/
```
(in this example, the remote repository is named `theoriginal`), then pull the updates into the `master` branch
```
git checkout master
git pull theoriginal master
```

