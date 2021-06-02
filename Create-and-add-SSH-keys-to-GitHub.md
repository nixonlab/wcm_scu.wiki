[About SSH](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/about-ssh):
"_Using the SSH protocol, you can connect and authenticate to remote servers and services. With SSH keys, you can connect to GitHub without supplying your username and personal access token at each visit._"

This is really useful and speeds things up when you are using git and working with a GitHub repository.

## Step 1: log in and get to the `.ssh` directory ##

- Log in to the entry point (e.g. pascal)

```
ssh hrg4001@pascal.med.cornell.edu
```

(substitute hrg4001 for your own username)

- Log in to curie

```
ssh curie
```

- You should be in your home directory 
- See if you already have an `.ssh` directory (you probably should)
    - The `.ssh` directory is a hidden directory so you should use the `-a` option from the `ls` command to see it (`ls -a`)
- Go to your .ssh directory (`cd .ssh`, or if for some reason you drifted somewhere `cd ~/.ssh`)
    - if the directory doesn't exist, create it and set its [permissions](https://en.wikipedia.org/wiki/Chmod#Octal_modes) with the [chmod](https://www.howtogeek.com/437958/how-to-use-the-chmod-command-on-linux/) command

```
mkdir -p ~/.ssh

chmod 700 ~/.ssh

cd  .ssh
```

The `~` thingy is a shorcut for your home, and the `.ssh` directory must be located there. The thingy is actually called [tilde](https://en.wikipedia.org/wiki/Tilde#Directories_and_URLs)

## Step 2: Generate ssh keys for github ##

```
ssh-keygen \
    -t rsa \
    -b 4096 \
    -C "`whoami`@`hostname`" \
    -f github_rsa
```

After you hit enter, ssh-keygen will ask for a passphrase, the uncomplicated way to go is to leave it empty (just hit enter)

## Step 3: Copy the public key to github ##

Github has [instructions](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to do this. You basically have to log in to your account; then go to settings > SSH and GPG keys > New SSH key; paste your **public** key (the contents of `github_rsa.pub`) in the box and assign an alias for the key (e.g. hrg4001_curie)

The tutorial suggests using xclip but you can also just do `less github_rsa.pub` and copy the key (the whole thing). Github will let you know if you did it wrong.

## Step 4: Make sure your `config` file is good to go ##

- You might already have a `config` file within your `.ssh` directory that you can edit using your favorite tool (e.g. `vi config`, `nano config`, etc)

- Add this to your config file

```
Host github*
    Hostname github.com
    User git
    IdentityFile ~/.ssh/github_rsa
```

- If you didn't already have a `config` file, create and edit it and then make sure it has the proper [permissions](https://en.wikipedia.org/wiki/Chmod#Octal_modes)

```
chmod 644 config
```

***

### About permissions ###

How to read the output of the `ls` command:

<img src="https://github.com/nixonlab/wcm_scu/blob/main/wiki_images/ls_-l.png" width="670" height="300">


How to understand the Mode section:

<img src="https://github.com/nixonlab/wcm_scu/blob/main/wiki_images/file-permissions.jpg" width="650" height="190">


These are the proper permissions for all the files involved with ssh keys:
- Your computer (host)
    - `.ssh` directory 700 (drwx------)
    - `config` file 644 (-rw-r--r--)
    - public key (`.pub` file) 644 (-rw-r--r--)
    - private key (e.g. `id_rsa`) on the client host 600 (-rw-------)
- The server
    - `authorized_keys` file on the server 600 (-rw-------)

(In this case, the server is GitHub so you don't really set those permissions, but think about if you were trying to add SSH keys from your computer to a work server)

***

### Making life easier ###

You can add aliases for [github commands](https://github.com/joshnh/Git-Commands) that you'll be using often

- edit your `~/.bashrc` file and add the following: 

```
    alias gs="git status"
    alias gd="git diff"
    alias gdc="git diff --cached"
    alias gc="git commit"
    alias gcm="git commit -m"
    alias ga="git add"
    alias gp="git push"
    alias gb="git branch"
    alias gl="git log"
    alias glc="git log --cc"
```