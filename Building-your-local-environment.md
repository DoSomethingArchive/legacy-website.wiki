### Sanity check

If your local environment is borked, check [this list of environment-breaking changes](https://github.com/DoSomething/dosomething/wiki/Environment-breaking-changes).

### Requirements

DoSomething uses [Vagrant 1.3.5](http://downloads.vagrantup.com/tags/v1.3.5) and [Salt](https://github.com/saltstack/salty-vagrant) for our development box. 
FYI, using newer versions of Vagrant 1.4.2 has worked well.

To get started, please confirm that you have [Vagrant](http://docs-v1.vagrantup.com/v1/docs/getting-started/) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads) installed.  For more information, go to https://www.virtualbox.org/wiki/Downloads.

Once Vagrant is available, you should have the `vagrant` command in your CLI. To install Salty Vagrant, run

`vagrant plugin install vagrant-salt`

* **Note**: If this is the first time you've run xcode you might encounter "ERROR: Failed to build gem native extension." Launch xcode and agree to the licensing terms or run gcc from the command line and "agree" to the terms. Running `vagrant plugin install` again should produce a clean install.

To check whether it's already installed on your machine, run

`vagrant plugin list`

### Setup

1) Fork the dosomething repo.  The dosomething repo's main branch is dev.

2) Clone your fork locally.

3) Because Vagrant uses [SSH agent forwarding](http://stackoverflow.com/questions/11955525/how-to-use-ssh-agent-forwarding-with-vagrant-ssh), make sure your local SSH key -- the one you use with GitHub -- is ready to be used. Try `ssh-add -L`. If your key is listed, you're good. If not, add it like this: `ssh-add ~/.ssh/[my key]`.

* **Note**: If you run `ssh-add` without arguments, it will add any of the 'standard' keys in: `$HOME/.ssh/identity, $HOME/.ssh/id_rsa, and $HOME/.ssh/id_dsa.`

4) To start up your environment,  run `vagrant up` from the local directory of the clone of the dosomething repo fork.  It will take some time to set everything up. 

5) When `vagrant up` is complete, run `vagrant ssh`.  This will take you into the mounted application. 

* **Note**: If you encounter the following during `vagrant up`, which typically happens when Vagrant is upgraded to 1.4.x+ :

*[web] The guest additions on this VM do not match the installed version of VirtualBox! In most cases this is fine, but in rare cases it can cause things such as shared folders to not work properly. If you see shared folder errors, please update the guest additions within the virtual machine and reload your VM.*

Add the vagrant plugin **vagrant-vbguest** to the local machine vagrant-vbguest, this will keep the **guest additions** version in sync with the VirtualBox version. 
`vagrant plugin install vagrant-vbguest`

`vagrant plugin list` will now list both **vagrant-vbguest** and **vagrant-salt**

* **Note**: You will encounter:
Installing the Window System drivers ...fail!
(Could not find the X.Org or XFree86 Window System.)
An error occurred during installation of VirtualBox Guest Additions 4.3.6. Some functionality may not work as intended.
In most cases it is OK that the "Window System drivers" installation failed.

This is not an issue as none of the X-Windows functionality is installed on the Ubuntu server by default. We do everything on the command line, none of that silly GUI stuff.

6) Run the following from `/vagrant` directory (**Important**) to install the site :

`ds build --install`
 additionally you can run  `ds build --install --dev` to enable devel and generate facts and campaigns

7) :coffee: time. Step 6 takes 20–30 mins to complete!

8) Edit your local (not your vagrant box!) host file and add the development hostname. This is required to make sure that securepages and cookies work properly.

`sudo vim /etc/hosts`

Add this line to the file, immediately after the `127.0.0.1 localhost` line and save:

`127.0.0.1 dev.dosomething.org`

9) You're done!
* Your environment will be available at localhost:8888.
* The webroot of localhost:8888 is the `/vagrant/html` directory. 

### ds script

The ds script will build your local environment using the [DoSomething installation profile](https://github.com/DoSomething/dosomething/wiki/DoSomething-Profile).  

`ds --help` will list out all of the various options for the script including:

* Running the build with from a clean database

* Running the build and using your existing database

The ds script creates a `html` directory in the working folder, which serves as the root directory of your localhost:8888.  It contains the Drupal codebase which is downloaded from drupal.org when the make files are run, including the contrib modules defined in the drupal-org.make file.

Contributed and custom modules, themes, and libraries will be found in the html/profiles/dosomething directory.  The "html/profiles/dosomething/modules/dosomething" directory is a symlink to the root directory "modules/dosomething", as is the corresponding themes directory (See #51)

### Drush

To run drush commands, you must be within the vagrant instance, and in the webroot:

` cd /vagrant/html`

### MySQL

To run MySQL, you must do so as root:

````
mysql -uroot
USE dosomething;
SHOW TABLES;
````

Additionally, you can connect with sql pro or other sql tools with credentials:

* MySQL Host: dev.dosomething.org
* Username: root
* Password: (none)
* Database: dosomething
* Port: 3306
* SSH Host: dev.dosomething.org
* SSH User: vagrant
* SSH Password: vagrant
* SSH Port: 2222


![sql-pro-details](http://f.cl.ly/items/2w3J251F2e3j0q3p2p3d/Screen%20Shot%202014-01-07%20at%201.41.27%20PM.png)


### Make Drupal faster in Vagrant

Vagrant's native file mount is slow. So is NFS (although it's a wee bit better). The best way to make Drupal run much faster is to run the code base inside Vagrant's native file system.

There's a Vagrant plugin that can then mount that Vagrant-native directory to your host machine, so you can still work with the files directly.

**We will eventually get this configured in Salt. Until then, follow these steps:**

* `vagrant plugin install vagrant-sshfs`
* `vagrant up`
* `vagrant ssh`
* Copy the whole file system mounted at `vagrant` somewhere else, for instance:

`% sudo tar czf /var/www/vagrant.tgz /vagrant`

`% cd /var/www`

`% sudo tar xzf vagrant.tgz`

`% sudo chown -R vagrant:vagrant vagrant`

* `/var/www/vagrant/html` is now your docroot, so you need to edit httpd's vhosts file (`/etc/apache2/sites-available/default`) so that the two lines that refer to the docroot are updated:

`DocumentRoot /var/www/vagrant/html`

`<Directory /var/www/vagrant/html/>`

* Test that this is loading: `sudo service apache2 restart` and load in a browser.

* Now, edit `/vagrant/Vagrantfile` so that this new directory is available on your local machine:

````
Vagrant.configure("2") do |config|
  config.sshfs.paths = { "/var/www/vagrant" => "/path/to/my/local/mount" }
````

* Note that `/path/to/my/local/mount` should not exist yet.
* `vagrant halt ; vagrant up`
* Verify that you can access the file mount now at `/path/to/my/local/mount`.