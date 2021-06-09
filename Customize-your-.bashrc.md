## Colored bash prompt

I use a different colored prompt for my local machine and remote ssh terminals
so I can easily tell which computer I am on. This is done by setting the `PS1` environment variable.

Here is a detailed article about customizing your prompt: [How to Customize (and Colorize) Your Bash Prompt](https://www.howtogeek.com/307701/how-to-customize-and-colorize-your-bash-prompt/)

The following lines in my WCM SCU `.bashrc` gives me a green prompt when I am logged in:

```bash
# Use a green color prompt
export PS1='\[\e[0;32m\][\u@\h \W]\$\[\e[0m\] '
```


## Directory history function `acd_func.sh`

The directory history function extends the `cd` command to store a history of recent directories.

**USAGE**

`cd --` shows the paths for recent directories with a selection number in front of each directory.

`cd -*num*` jumps to the corresponding directory from the history:
* `cd -1` jumps to the previous directory,
* `cd -2` jumps to the directory before the previous directory
* etc.

**INSTALL**

Copy the script [`acd_func.sh`](https://github.com/nixonlab/wcm_scu/blob/main/scripts/acd_func.sh) to your home directory, and source the file in your `.bashrc`.

For example, if you save the file as `~/.acd_func.sh`, add the following to your `.bashrc`:

```bash
# cd history function
. $HOME/.acd_func.sh
```

The directory history function is by Petar Marinov and is in the public domain. See [https://linuxgazette.net/109/marinov.html](https://linuxgazette.net/109/marinov.html).




