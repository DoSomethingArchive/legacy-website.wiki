### Prerequisites

#### Install VirtualBox

[Available here.](https://www.virtualbox.org/) We haven't seen any problems from running different versions, so just grab the latest.

#### Vagrant
Once you've [installed Vagrant](http://www.vagrantup.com/), you should have the `vagrant` command in your CLI.

#### Set NFS as mount option
Set the following environment variable to tell Vagrant to use NFS
(in `.bash_profile` or something of the likes)

`export DS_VAGRANT_MOUNT_NFS="true"` 

### Vagrant Setup
1. Fork the dosomething repo.  The dosomething repo's main branch is dev.

2. Clone your fork locally.

3. Because Vagrant uses [SSH agent forwarding](http://stackoverflow.com/questions/11955525/how-to-use-ssh-agent-forwarding-with-vagrant-ssh), make sure your local SSH key -- the one you use with GitHub -- is ready to be used. 

 * From your host, try `ssh-add -L`. If your key is listed, you're good. 

 * If not, run `ssh-add` without arguments. It will add any of the 'standard' keys in: `$HOME/.ssh/identity, $HOME/.ssh/id_rsa, and $HOME/.ssh/id_dsa.` (To add a key with a nonstandard name, specify it like `ssh-add /path/to/key`.)

4. To start up your environment, run `vagrant up` from the local directory of the clone of the dosomething repo fork.
 * During this process you will be asked for a password, it's asking for the password on your computer


### Application setup

1. From the original repo directory, run `vagrant ssh`.  This will open a terminal into the vagrant vm.
2. Run the following from `/var/www/dev.dosomething.org` directory (**important:** make sure you're in the right directory) to install the site. It might go a lot faster to be plugged into the office network via a network cable rather than using wi-fi. But the cable has to remain plugged in for the duration, otherwise, you may cause a process to hang.


  * `cd /var/www/dev.dosomething.org`
  * `bin/ds build --install`\*
  * `bin/ds pull stage`
  * `ln -s hooks/pre-commit .git/hooks/pre-commit` _run from within the /vagrant directory and this is only needed on the first setup_

3. :coffee: time. Step 3 takes 10–30 mins to complete, depending on your machine's happiness.

4. Edit your local (not your vagrant box!) host file and add the development hostname. This is required to make sure that cookies work properly.

  `sudo vim /etc/hosts`  
   
   Add this line to the bottom, and save:  
  `127.0.0.1 dev.dosomething.org`

5. You're done!

   * Your environment will be available at http://localhost:8888/ and http://dev.dosomething.org:8888/.
   * The webroot in Vagrant is the `/var/www/dev.dosomething.org/html` directory.

