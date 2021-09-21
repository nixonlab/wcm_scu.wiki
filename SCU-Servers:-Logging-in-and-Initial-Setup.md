### Gaining access to computational resources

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
* Before attempting to login, review the subsection "Avoiding Fail2ban and SSH Proxy" in [the SCU article on configuring SSH keys and ~/.ssh/config](https://wcmscu.atlassian.net/wiki/spaces/WIKI/pages/262292/SSH+key+setup). 

### Accessing the gateway servers

The gateway servers that we can access are: 
* pascal.med.cornell.edu
* aristotle.med.cornell.edu
* aphrodite.med.cornell.edu

To ssh into the servers (for example, pascal), enter the following command on your terminal. You will be prompted to enter your password. After successfully entering your password, please follow the instructions on the screen.

```
ssh [username]@pascal.med.cornell.edu
```

_[More to be added]_

### Slurm

Tasks should always be run via Slurm, and not on the login node.

_[More to be added]_
