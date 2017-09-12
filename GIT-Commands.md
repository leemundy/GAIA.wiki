### Updating your local version of GAIA. 
Your local version of all files is NOT automatically updated. You need to "pull" down the latest version to remain in sync with the git archive. Generally, you should do this every time you start to work. The process is painless.

cd "your-GAIA-base-directory"

git pull


### Making new files

To make a new file, you should create it normally, by whatever procedure, on the linux system. You can play with the file. It is your private file. When you want the file added to the git archive you need to (no quotes in your actual command):

git add "your-file-name"

git ci "your-file-name"

git push