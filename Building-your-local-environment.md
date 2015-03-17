_For troubleshooting tips, [see the FAQ](https://github.com/DoSomething/dosomething/wiki/Building-your-local-environment#troubleshooting) at the bottom of this page._

### Sanity check

If your local environment recently got borked, check [this list of environment-breaking changes](https://github.com/DoSomething/dosomething/wiki/Environment-breaking-changes).

### The basic parts

We use [Vagrant](http://www.vagrantup.com/) to manage the virtual app server.

In a [separate project](https://github.com/DoSomething/salt-platform), you can see how we use [Salt Stack](http://www.saltstack.com/) via a [Vagrant plugin](https://github.com/saltstack/salty-vagrant) to provision and configure the software on the server image.

For this project, however, you only need to `vagrant up`.

At the end of this installation routine, you'll have __two identical directories__ on your host machine:

* __dosomething__: This is where you originally cloned the repo. Use this directory for Vagrant operations: `vagrant up`, `vagrant halt`, etc. **Note**: To get DevOps updates to the dosomething repo do a `git pull` in __dosomething__.
* __dosomething-mount__: This is the actual app code that will power your Vagrant web site. Do all of your app development in here.

[Read more about these directories and SSH-FS.](/DoSomething/dosomething/wiki/Vagrant-and-file-sharing:-SSHFS)

### Prerequisites

#### Install VirtualBox

[Available here.](https://www.virtualbox.org/) We haven't seen any problems from running different versions, so just grab the latest.

#### Install OSXFUSE / SSHFS

Don't use [Homebrew](http://brew.sh/) to install these packages. Instead, get them here:

* [OS X FUSE](http://osxfuse.github.io/): Install latest version, then restart your machine
* [SSHFS](https://github.com/osxfuse/sshfs/downloads): Install latest version

At this point, you should see `sshfs` as an executable on the command line, probably at `/usr/local/bin/sshfs`. This is necessary to proceed.

#### Vagrant
Once you've [installed Vagrant](http://www.vagrantup.com/), you should have the `vagrant` command in your CLI. Confirm your version:

````% vagrant -v
Vagrant 1.6.5````

Very nice.

#### Create mount point

The Vagrantfile introduced in [this pull request](https://github.com/DoSomething/dosomething/pull/2390) sets the SSHFS-mounted directory as `../dosomething-mount`, i.e., one directory level up from where you've checked out the repo. So, within your main repo directory, simply

`mkdir ../dosomething-mount`

#### Vagrant plugin: SSHFS

`vagrant plugin install vagrant-sshfs`

#### Vagrant plugin: VB Guest Additions

This keeps the injected VirtualBox OS additions up to date in your Vagrant boxes.

`vagrant plugin install vagrant-vbguest`

### Vagrant setup

1. Fork the dosomething repo.  The dosomething repo's main branch is dev.

2. Clone your fork locally.

3. Because Vagrant uses [SSH agent forwarding](http://stackoverflow.com/questions/11955525/how-to-use-ssh-agent-forwarding-with-vagrant-ssh), make sure your local SSH key -- the one you use with GitHub -- is ready to be used. 

* From your host, try `ssh-add -L`. If your key is listed, you're good. 

* If not, run `ssh-add` without arguments. It will add any of the 'standard' keys in: `$HOME/.ssh/identity, $HOME/.ssh/id_rsa, and $HOME/.ssh/id_dsa.` (To add a key with a nonstandard name, specify it like `ssh-add /path/to/key`.)

4. To start up your environment, run `vagrant up` from the local directory of the clone of the dosomething repo fork.

5. When `vagrant up` is complete, you should see an identical file listing in `../dosomething-mount`. The first time you do this, it may take some time for the mount to complete and for the files to show.

* **Note**: On your first run, you may encounter this, which you can ignore.

> Installing the Window System drivers ...fail!
> (Could not find the X.Org or XFree86 Window System.)
> An error occurred during installation of VirtualBox Guest Additions 4.3.6. Some functionality may not work as intended.
> In most cases it is OK that the "Window System drivers" installation failed.

This is not an issue as none of the X-Windows functionality is installed on the Ubuntu server by default. We do everything on the command line, none of that silly GUI stuff.

### Application setup

1. From the original repo directory, run `vagrant ssh`.  This will open a terminal into the vagrant vm.

2. If this is the first time you ran `vagrant up`, make sure to run the setup
script: `/home/dosomething/bin/setup-www`. This will deploy your local DoSomething distribution to the base directory `/var/www/dev.dosomething.org` in the vm.

3. Run the following from `/var/www/dev.dosomething.org` directory (**important:** make sure you're in the right directory) to install the site. It might go a lot faster to be plugged into the office network via a network cable rather than using wi-fi. But the cable has to remain plugged in for the duration, otherwise, you may cause a process to hang.


  * `cd /var/www/dev.dosomething.org`
  * `bin/ds build --install`\*
  * `bin/ds pull stage`
  * `ln -s hooks/pre-commit .git/hooks/pre-commit` _run from within the /vagrant directory and this is only needed on the first setup_

4. :coffee: time. Step 3 takes 10–30 mins to complete, depending on your machine's happiness.

5. Edit your local (not your vagrant box!) host file and add the development hostname. This is required to make sure that cookies work properly.

  `sudo vim /etc/hosts`  
   
   Add this line to the bottom, and save:  
  `127.0.0.1 dev.dosomething.org`

6. You're done!

   * Your environment will be available at http://localhost:8888/ and http://dev.dosomething.org:8888/.
   * The webroot in Vagrant is the `/var/www/dev.dosomething.org/html` directory. In your host machine, it's `../dosomething-mount`.

> \* `--install` is required again since [#2809](/DoSomething/dosomething/pull/2809)

### ds script

The ds script will build your local environment using the [DoSomething installation profile](https://github.com/DoSomething/dosomething/wiki/DoSomething-Profile).  

`ds --help` will list out all of the various options for the script including:

* Running the build with a clean database

* Running the build and using your existing database

The ds script creates a `html` directory in the working folder, which serves as the root directory of your localhost:8888.  It contains the Drupal codebase which is downloaded from drupal.org when the make files are run, including the contrib modules defined in the drupal-org.make file.

Contributed and custom modules, themes, and libraries will be found in the html/profiles/dosomething directory.  The "html/profiles/dosomething/modules/dosomething" directory is a symlink to the root directory "modules/dosomething", as is the corresponding themes directory (See #51)

**Note**: If you're editing files in `dosomething-mount/lib` but the browser doesn't reflect your changes, you may have run `ds` from the `/vagrant/bin` directory (_muy incorrecto_). To fix this, simply log in into your vagrant box and repeat "Application Setup" step 2 again. Make sure you're running new `ds` script from `/var/www/dev.dosomething.org/bin`.

**Note**: Do not use `sudo` when running the `ds` script as ownership and access settings are important to the script which should be setup as part of the script process. Doing a fresh `ds build --install` will reset all of the ownership / access settings.


### Drush

To run drush commands, you must be within the Vagrant instance, and in the webroot:

`cd /var/www/dev.dosomething.org/html`

### MySQL

To run MySQL, you must do so as root:

````
mysql -uroot
USE dosomething;
SHOW TABLES;
````

If you're feeling drush-y:

````
cd /var/www/dev.dosomething.org/html
drush sql-cli
````

Additionally, you can connect with sql pro or other sql tools with credentials:

* MySQL Host: dev.dosomething.org
* Username: root
* Password: (none)
* Database: dosomething
* Port: 3306
* SSH Host: dev.dosomething.org
* SSH User: dosomething
* SSH Password: dosomething
* SSH Port: 2222

![sql-pro-details](https://files.slack.com/files-pri/T024GV2BW-F042EG1RT/pasted_image_at_2015_03_17_10_50_pm.png)



### Troubleshooting

_Add your questions here._

#### Something is just sucking. Something with Vagrant.

It's probably your Vagrant version. Use [version 1.5.4](http://www.vagrantup.com/download-archive/v1.5.4.html). We've seen no problems from downgrading over an existing version.

After you install version 1.5.4, do a `vagrant plugin update` to ensure that Vagrant and the plugins are happy with each other.

#### I ran the build, but I get "Operation not permitted" errors when syncing files from stage.

You may have borked permissions. Did you run something as root?

If you get "Operation not permitted" on a particular file, e.g., `/var/www/path/to/file.php`, look at the permissions:

`ls -l /var/www/path/to`

`ls -l /var/www/path`

Does root own any of those?

#### I'm missing the alias for `ds pull stage`.

Pull the latest upstream and run `vagrant provision`.

#### When I run `ds pull stage`, drush says is can't find "target @self".

You have to build the app first. Drush won't be able to define `@self` unless it can identify a functioning Drupal installation, which needs to be at `/var/www/dev.dosomething.org/html`. Just remember to run `ds build` before you try any `ds pull` commands.

#### When I run `bin/ds pull stage`, during `pulling down db from staging`, I get errors that include `The command could not be executed successfully ... Permission denied (publickey)`.

* You may need to have your public ssh key added to the staging server. Check with Morgan / devops about this.

* You may need to add your SSH keys to you local system again even if you did it before and followed all these steps. See **Vagrant setup** above, step 3 regarding SSH.

#### My `dosomething-mount` no longer has any files, and `vagrant up` is showing errors like these:
````
umount(/Users/aschachter/Development/dosomething-mount): Resource busy -- try 'diskutil unmount'
==> default: Mounting SSHFS for `/var/www/dev.dosomething.org` to `../dosomething-mount`
/Users/aschachter/.vagrant.d/gems/gems/vagrant-sshfs-0.0.5/lib/vagrant-sshfs/builders/host.rb:34:in `port': undefined method `[]' for nil:NilClass (NoMethodError)
	from /Users/aschachter/.vagrant.d/gems/gems/vagrant-sshfs-0.0.5/lib/vagrant-sshfs/builders/host.rb:18:in `mount'
````

Try this:
````
diskutil unmount force ../dosomething-mount
vagrant up
````

#### I try to rebuild with `bin/ds build`, but it returns `rm: … Permission denied`
The errors look like this:
```
rm: cannot remove `/var/www/dev.dosomething.org/html/sites/default/settings.php': Permission denied
rm: cannot remove `/var/www/dev.dosomething.org/html/sites/default/files': Permission denied
rm: cannot remove `/var/www/dev.dosomething.org/html/sites/default/settings.local.php': Permission denied
rm: cannot remove `/var/www/dev.dosomething.org/html/sites/default/settings.stage.php': Permission denied
rm: cannot remove `/var/www/dev.dosomething.org/html/sites/default/default.settings.php': Permission denied
```

This happens because Drupal automatically secures setting files by forcing read-only mode, even for its rightful owner.  
You can fix it by running: `sudo chmod -R u+rw /var/www/dev.dosomething.org/html/sites/default`.

#### I got `mount@/dev/osxfuse0: Socket is not connected` error during `vagrant up` or `vagrant ssh`
This error is just a terrible way of saying that Vagrant can't reach SSH server on its virtual machine.
You can connect to it manually and check actual SSH connection error: `ssh -p2222 vagrant@127.0.0.1`.

Most often the error will look like this:
```
The authenticity of host '[127.0.0.1]:2222 ([127.0.0.1]:2222)' can't be established.
ECDSA key fingerprint is 11:5d:55:29:8a:77:d8:08:b4:00:9b:a3:61:93:fe:e5.
```
It means that your SSH client has wrong record of the server signature. Sometimes it's caused by other Vagrant box that got this signature overridden with its own.
To fix it, just open `~/.ssh/known_hosts` file and remove a line which starts with '[127.0.0.1]:2222'. After that you will be able to connect Vagrant SSH server as usual.

You can also disable key checking for your local machine by adding the following lines to your `~/.ssh/config` file. This will disable these errors if you are switching between multiple Vagrant boxes on the same machine:
```
Host 127.0.0.1
   StrictHostKeyChecking no
   UserKnownHostsFile=/dev/null
```

#### During `bin/ds build --install` I get several errors related to `WD Apache Solr`.

If you're not working with Solr, you can safely ignore these errors.

#### `dosomething/drupal` box takes forever to download.
Sometimes during first `vagrant up` or when `dosomething/drupal` box removed manually it takes up to 5-8 hours to download. It such cases just stop the vagrant by hitting `ctrl+c` and run `vagrant up` again. Normal download time is 15-30 minutes.

#### Can't connect to Sequel Pro

May happen upon a new build of your Vagrant box.  If your SSH tunnel fails, with an error like so:
````
debug1: Server host key: RSA 06:58:fa:6d:4c:d7:2c:80:25:9a:d9:0f:ad:f7:b9:9f
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
06:58:fa:6d:4c:d7:2c:80:25:9a:d9:0f:ad:f7:b9:9f.
Please contact your system administrator.
Add correct host key in /Users/aschachter/.ssh/known_hosts to get rid of this message.
Offending RSA key in /Users/aschachter/.ssh/known_hosts:28
RSA host key for [dev.dosomething.org]:2222 has changed and you have requested strict checking.
Host key verification failed.
````

Try the following steps:
* On your local machine, edit your .ssh/known_hosts file
* Remove the line for dev.dosomething.org
