## Gaining access to computational resources

The following tasks must be completed to gain access to computational resources:
* A request must be filed with scu@med.cornell.edu.
* You must have access to a device tagged my ITS.
* You must have access to the WCMC WiFi (The WCMCGuest WiFi network or eduroam will not work).

Once access to the computational resources have been granted, you will receive an email to set up your password. The email will also contain your username (most likely to be the same as your CWID).
* Please visit https://scu.med.cornell.edu/sspr. Enter your username.
* Confirm your username and enter the security key that will have been sent to your registered e-mail. If you no longer have access to this e-mail, please contact scu@med.cornell.edu.
* Enter and confirm your new password.
* Passwords can also be changed by visiting this link or by logging into a Gateway Server then using the "passwd" command.
* You can now access the WCM compute resources and documentation.
* Before attempting to login, review the subsection "Avoiding Fail2ban and SSH Proxy" in [the SCU article on configuring SSH keys and ~/.ssh/config](https://wcmscu.atlassian.net/wiki/spaces/WIKI/pages/262292/SSH+key+setup). Instructions directly from the SCU article are also placed below.


## Setting up SSH keys and avoiding Fail2ban and SSH Proxy

First, check to see if you have ssh keys set up:

```
ls -ltr ~/.ssh
```

If the output shows the files id_rsa and id_rsa.pub,you already have keys in place. If the output does not show those files, then generate them with the following command:

```
ssh-keygen -t rsa -b 4096
```

Follow the instructions on your screen, and accept the default key location. This will create two new files: id_rsa and id_rsa.pub, which are your private and public keys, respectively. Do NOT share your private key with anyone! SCU has a shared home directory which will allow key-based authentication across all HPC nodes.  For this to work add the public key you generated to your authorized_keys file. The following command will create the file if it doesn't already exist.

```
cd ~/.ssh
cat id_rsa.pub >> authorized_keys
```

Fail2ban will block invalid connection attempts when users attempt multiple logins with wrong username. When logging into a server if you don't explicitly specify username then the default for ssh is to try username of current user.  So if your laptop has the username of "joe" then typing "ssh aphrodite.med.cornell.edu" will include "joe" as the user for authentication.  This will trigger a ban. To avoid this, use ~/.ssh/config on your laptop, desktop, etc, and specify username for a given set of hosts. 

Edit the following code, remove the comments, and add it to the end of your ~/.ssh/config file.

```
Host *.pbtech # this will allow connecting to internal HPC network
User scu_ldap_username # change to your user name
ProxyCommand ssh -W %h:%p scu_ldap_username@gateway.med.cornell.edu #allows automatic proxying to HPC network - change to aphrodite, pascal, or aristotle
ControlMaster auto
ControlPersist 60
ServerAliveInterval 120
IdentityFile ~/.ssh/your_private_key # by default ~/.ssh/id_rsa will be tried though use this if you named it something else
 
Host *.med.cornell.edu # this will allow connecting to gateway servers
User scu_ldap_username # change to your user name
ControlMaster auto
ServerAliveInterval 120
ControlPersist 60
IdentityFile ~/.ssh/your_private_key # by default ~/.ssh/id_rsa will be tried though use this if you named it something else
```

## Accessing the gateway servers and looking at the file system

The gateway servers that we can access are: 
* pascal.med.cornell.edu
* aristotle.med.cornell.edu
* aphrodite.med.cornell.edu

To ssh into the servers (for example, pascal), enter the following command on your terminal. You will be prompted to enter your password. After successfully entering your password, please follow the instructions on the screen (Say yes to both prompts). 

```
ssh [username]@pascal.med.cornell.edu
```

If you set up your ssh keys correctly, you should be able to just do this:

```
ssh pascal.med.cornell.edu
```

For pascal and aphrodite, the file system is known as "athena". Once logging in, run the following commands to make sure you have been added to the nixonlab group, and to make sure that you have a directory in scratch.

```
groups 
# if nixonlab shows up, then you are already in the group
cd /athena/nixonlab/scratch/[username] 
# if you are able to cd into this directory, then you're good to go! If not, email SCU so that they can set this up for you
```

Take a look at `/athena/nixonlab/scratch/`. You'll notice that in addition to the user directories, there are two more directories: `projects` and `databases`. These is where some of the Nixon Lab's other projects/files are stored. These directories are accessible by all users.


## Accessing the Panda cluster to run jobs

The gateways (pascal, aphrodite, aristotle) are not as secure, and are not meant to be used for running jobs. According to the SCU documentation, these gateways can be used for "everyday interactive use such as editing files, writing programs, as a point of entry to other systems, etc", but NOT for any processor or I/O intensive work. If you can, avoid using the gateways for most things. Instead, these jobs are run on the Panda cluster. The submit host for the Panda cluster is curie.pbtech. We can submit jobs to Panda cluster from this server using "srun" or "sbatch." To access curie, simply ssh from inside one of the gateway servers, enter your password, and you're good to go!

```
ssh curie
```

## Slurm

Tasks should always be run via Slurm.

_[More to be added]_
