### Requirements

DoSomething uses Vagrant and [Vagrant](http://docs-v1.vagrantup.com/v1/docs/getting-started/) and [Salt](https://github.com/saltstack/salty-vagrant) for our development box.

To get started, please confirm that you have [Vagrant](http://docs-v1.vagrantup.com/v1/docs/getting-started/) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads) installed.  For more information, go to https://www.virtualbox.org/wiki/Downloads.

Once Vagrant is available, you should have the `vagrant` command in your CLI. To install Salty Vagrant, run

`vagrant plugin install vagrant-salt`

To check whether it's already installed on your machine, run

`vagrant plugin list`

### Setup

1. Fork the dosomething repo.  The dosomething repo's main branch is dev.

2. Clone your fork locally.

3. Because Vagrant uses [SSH agent forwarding](http://stackoverflow.com/questions/11955525/how-to-use-ssh-agent-forwarding-with-vagrant-ssh), make sure your local SSH key -- the one you use with GitHub -- is ready to be used. Try `ssh-add -L`. If your key is listed, you're good. If not, add it like this: `ssh-add ~/.ssh/[my key]`.

4. To start up your environment,  run `vagrant up` from the application directory.  It will take some time to set everything up. 

5. When `vagrant up` is complete, run `vagrant ssh`.  This will take you into the mounted application.  
    * Your environment will be available at localhost:8888, although Drupal is not installed yet (see next step).
    * The webroot of localhost:8888 is the `/vagrant/html` directory. You can `cd /vagrant/html` after running `vagrant ssh` to edit your files.

6. Run the following from `/vagrant` directory to install the site :

`sh ds build --install`.

7.  Edit your local host file and add the development hostname.  This is required to make sure that securepages and cookies work properly.

````
sudo vim /etc/hosts
````

Add this line to the file and save:

````
127.0.0.1 dev.dosomething.org
````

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