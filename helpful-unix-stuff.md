## Changing your default editor to nano
Go to Terminal  ... 

type (this should work from most directories): `nano ~/.bash_profile`

Or you can go to your home directory and just type: `nano .bash_profile`

Now you are in the file, you need to add to the bottom:

`export EDITOR=nano`

`export VISUAL="$EDITOR"`

Save and close the file! (You probably need to restart your computer for this to take effect.)

Some helpful links are [here](https://askubuntu.com/questions/29239/where-is-bash-profile) and [here](https://unix.stackexchange.com/questions/501862/how-can-i-set-the-default-editor-as-nano-on-my-mac).