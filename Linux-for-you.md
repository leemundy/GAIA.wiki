# Linux Commands, tools, and scripts

When you are in linux, you are in the c-shell (or Bourne shell or whether name-shell -- don't worry about the difference for now. The c-shell is a powerful tool for many tasks; it is a lousy tool for other tasks. It essential that you master the basics. For the commands and tools that follow, if a word appears in " " with a generic sounding name, for example "file-name", then you are meant to just type in that location the name of your target file without quotes.

## Standard commands:

**ls**  ---             lists files in current directory

**cd "dir-name"** ---   moves you into the dir-name directory if it is below the current directory

**cd**  ---             moves you to your home directory

**cd ..**  ---          moves you up one directory level from your current level

**pwd**       ---       print the full path name of the directory that you are currently in

**cat "file-name"** --- lists complete contents of a file to the screen; only useful for ascii files

**more "file-name"** --- list one-screen-full of the contents of a file to the screen. Hit space bar to get
                     the next screen-full of listing.

**less "file-name"** --- like the 'more' command except that it allows you to use the up/down arrow to move up/down in the file

**mv "current-file-name" "new-file-name"** ---   renames "current-file-name" to "new-file-name". NOT copies; renames.

**cp "file-name" "copy-file-name"**  ---           copies the contents of "file-name" into a new file named "copy-file-name" WITHOUT deleting "file-name"

**rm "file-name"** ---   deletes "file-name" from the system. It is gone, dead, not recoverable.

**rm -r "directory-name"** -- removes a directory and the files in that directory

**mkdir "directory-name"** -- makes a new directory in your current directory location

## Useful linux tools:
**">"**    ---     This is the "redirect" symbol in the c-shell. It allows you to direct an output to
                   a location other than the screen. For example,
                 ls > <file-name>    sends a listing of the files in the current directory to the file named
                                      <file-name>

**"<"**   ---     This symbol makes a program get its input from a file rather than the command line. The use would be:  my-program-executible < my-input-file

**"|"**   ---   This is the "pipe" symbol. It tells the linux operating system to send the output from one command
                                  to the next command as its input. For example:
                                  "ls | grep fred" causes the output from "ls" which is a list of file names to 
                                  become the input to "grep" and grep will only produce an output to the screen
                                  if "fred" is one of the files in the list.

**grep "expression" "file-name"**  ---   grep allows you to search for every occurence of "expression" in the file "file-name"
                                 There are some special characters that need to surrounded by " ", but standard
                                 alphanumeric characters are find.

**awk '{command-string}' "file-name"**  --- awk is an amazing program that can do lots of things with an ascii table file. Fundamentally, it reads the file line-by-line and parses each line into "words" separated by spaces. "Words" can contain numbers or letters or both. If a set of one or more "words" contains pure numbers, awk can perform simple numerical operations on the numbers in one or more "words" to produce an output number. Its flexibility is best illustrated in some of the scripts which are in the next section (TBD).

**sed**  --- sed is a stream editor. This means that it performs repeated operations throughout a file in a non-interactive mode. For example, if you wanted to replace all occurrences of the character string "fred" in a file with the character string "Fred", this could be done with one simple command with sed without you ever looking at the file. Another example is that you could replace all occurrences of "," in a file with " " (a space) which would change a CSV file (comma separated values) into a space separated values which awk could then handle. The use of sed is best illustrated with real examples which are in the next section (TBD).

## Examples of useful scripts