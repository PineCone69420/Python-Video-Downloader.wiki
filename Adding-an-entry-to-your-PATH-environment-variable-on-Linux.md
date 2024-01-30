# How to add an entry to your PATH environment variable in Linux

Upon installing PIP on Linux, you may get a warning that looks something like this:

    "Warning: pip, pip3, and python are installed at /home/user/.local/bin which is not on your PATH. Please add this folder or suppress this error."

If this is the case for you, you MUST add the path displayed on your terminal to your PATH. Otherwise the program will fail to find pip and install it again. and again. and again. and aga-

To fix this warning, first you must:

## Step One

Open a terminal and type `nano ~./bashrc`

## Step Two

**NOTE: You cannot use your mouse in the Nano editor!**
If you do something that causes an unexpected result, press CTRL + C and start over.

Use your DOWN arrow key to scroll to the bottom of the file. 

Then press enter twice.

Then type`export PATH=directory/shown/in/your/terminal/window:$PATH` to the bottom of the bashrc file.

**If you wish to paste inside the nano editor, you MUST use the following keyboard shortcut as Nano does NOT respect CTRL+V for paste.**

**Paste Keyboard Shortcut: CTRL+SHIFT+V**

## Step Three

Once you have finished adding the export command, press CTRL+S to save and CTRL+C to exit.

Then type `soruce ~/.bashrc` to load the export command to the current terminal.

Then try to install PIP again. You should no longer see that warning pop up.

**If you still see the warning message pop up:** Make sure you have typed the command in the bashrc file correctly, along with the path.

If you are unable to remove this warning, please use duckduckgo.com or ask someone for help.
