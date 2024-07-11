## Changing your default editor to nano
Go to Terminal  ... (**if you are using a new computer your default may be zsh, these instructions are for bash**)

type (this should work from most directories): `nano ~/.bash_profile`

Or you can go to your home directory and just type: `nano .bash_profile`

Now you are in the file, you need to add to the bottom:

`export EDITOR=nano`

`export VISUAL="$EDITOR"`

Save and close the file! (You probably need to restart your computer for this to take effect.)

Some helpful links are [here](https://askubuntu.com/questions/29239/where-is-bash-profile) and [here](https://unix.stackexchange.com/questions/501862/how-can-i-set-the-default-editor-as-nano-on-my-mac).

## Personalizing your git experience and command terminal

Example code for color-coding the git experience is found [here](https://medium.com/ag-grid/git-on-the-command-line-improving-the-experience-5a604cb14cf6). A more in-depth tutorial about configuring, personalizing, and formatting git is [here](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration) - no one in the lab has used this page yet so if you use it, please give an update about how useful it is!

A helpful tutorial on how to add colors to the command prompt and personalize what the prompt itself includes is found [here](https://medium.com/@adamtowers/how-to-customize-your-terminal-and-bash-profile-from-scratch-9ab079256380)

## Links etc.

Software Carpentry's [Unix Shell teaching notes](http://swcarpentry.github.io/shell-novice/guide/) -- lots here