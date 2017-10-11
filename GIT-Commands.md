### How to get your first GAIA git repository

In a fresh user account, there will of course be no GAIA repository. So the very first time you will need to create one. Typically

      git clone https://github.com/leemundy/GAIA

which will create a new directory, **GAIA**, in the directory from where you issued this command. You will get an error if there is an pre-existing directory with that name.

### Updating your local version of the GAIA Git repository. 

Your local version of all files is NOT automatically updated. You need to "pull" down the latest version to remain in sync with the git archive. Generally, you should do this every time you start to work. The process is painless.

      cd GAIA
      git pull 

You can actually do a git pull from anywhere in the your local git tree. But you must be in the tree.

### Making new files

To make a new file, you should create it normally, by whatever procedure, on the linux system. You can play with the file. It is your private file. When you want the file added to the git archive you need to (no quotes in your actual command):

      git add    "your-new-file-name"
      git commit "your-new-file-name"
      git push

Note that you cannot successfully complete a "push" if you local git version is not up to date with the current master archive. You will get an error message when you try the "push". The solution is to do a "git pull" and then to try the "push" again.

### Adding only modified files
      git status
      git add -u
      git commit
      git push 

### Adding a number of new files to the git master

If you have a number of files to add, you need to do the "git add" above for each file individually. Fortunately, you can do the commit and push globally.... but be careful all files that have been "add"ed anywhere in your git tree will be pushed up to the master. The commands are:

      git commit
      git push

### Moving a file from one directory to another in a git tree

Say you want to move "file-name" to an existing sub-directory in your current directory. Then

      git mv "file-name" "target-directory-name"
      git commit
      git push

### Removing a file from a git tree

No No No. Do NOT use the linux rm command. That will only remove it from your person git tree but it is still on the secret git listing of tree contents and will be re-loaded whenever you do a "git pull". You need...

      git rm "file-name"
      git commit
      git push

### Help on git

Other than via [google](https://www.google.com/), and looking on [github](https://github.com), there are some quick ways on the unix command line to get help. Here are some examples:

      git --help
      man git
      git add --help

The last example shows that on each "git verb" (**add** in this case) you can get more detailed help.

### Is your git repository not properly uploading or downloading files?

Most likely you are not properly synced with the parent repository. First thing to try is to pull down the latest version. Don't worry, this will not remove any new files that you have created; do worry that it will try to merge any files existing in the repository that you have modified but not committed and pushed. It should warn you about this and give you options... so...

       git pull

If you want to be more gentle first, you can use git status to see what git thinks has changed on your local repository and the status of those changes.

       git status

The most likely situation is that you have made local changes but (1) not committed them, (2) not added them, or (3) done a unix level "rm" or "mv"... which is bad. If you have manipulated (rm, mv) files that are registered in the git repository (add and commit), your easiest fix is to "undo" what you did and re-do the same action with the appropriate git command ("git rm" or "git mv").

Is your problem that you deleted a file locally but you want it back... it is there in the web-page but you cannot seem to get it to download... The likely problem is that you removed it locally so the repository now thinks
that you don't want it. Use

     git checkout "file name"

Again "git status" is useful for looking for the source of your troubles.

### Personal Working files in your local repository are allowed!

You can work in your local git repository. Recreate files. Edit files. Delete files. For example, if you are downloading from an archive and are not sure of the result; doing it many times trying to get the right output. Just DO NOT "git add" the files until you feel that you are ready for the team to know about your new file. Once you do a "git add" then a "git commit" from anywhere in the tree will commit all files that have been added locally -- and everyone will have the files added to their repository when they do a "git pull". Again, "git status" will tell you about files that you have created in your git tree but not added or committed. Don't panic... it is fine... if these are working files and you don't need/want the team to see them. 