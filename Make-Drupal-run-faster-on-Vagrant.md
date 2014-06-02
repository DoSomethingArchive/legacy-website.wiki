## Vagrant ssh-fs: Good times

Vagrant's native file mount is slow. So is NFS (although it's a lot better). The best way to make Drupal run much faster is to run the code base inside Vagrant's native file system.

There's a Vagrant plugin that can then mount that Vagrant-native directory to your host machine, so you can still work with the files directly.

__N.b.__ [This pull request](https://github.com/DoSomething/dosomething/pull/2390) updates the Salt provisioning logic to handle most of the work for you, but you need to get the prerequisites out of the way. Onward.

### Prerequisites

#### Install OSXFUSE / SSHFS

Don't use [Homebrew](http://brew.sh/) to install these packages. Instead, get them here:

* [OS X FUSE](http://osxfuse.github.io/): Install latest version, then restart
* [SSHFS](https://github.com/osxfuse/sshfs/downloads): Install latest version

At this point, you should see `sshfs` as an executable on the command line, probably at `/usr/local/bin/sshfs`. This is necessary to proceed.

#### Install Vagrant SSHFS plugin

`vagrant plugin install vagrant-sshfs`

#### Create mount point

The Vagrantfile introduced in [this pull request](https://github.com/DoSomething/dosomething/pull/2390) sets the SSHFS-mounted directory as `../dosomething-mount`, i.e., one directory level up from where you've checked out the repo. So, within your main repo directory, simply

`mkdir ../dosomething-mount`

### Run the jamz

`vagrant up`

The first time you run this, Salt will provision the fresh Ubuntu box. This includes copying the repo directory from its default internal mount point, `/vagrant`, to an internal directory, `/var/www/vagrant`. The http and https Apache httpd vhosts will look at `/var/www/vagrant/html` as the docroot.

Once Salt is finished, Vagrant will attempt to reverse-mount `/var/www/vagrant` to your host machine's `../dosomething-mount` using SSHFS. Since this is an SSH connection to a new IP (the Vagrant box), you'll see the usual dialog to accept a new SSH connection. Answer yes to this (duh).

If you see no errors, then the directory at `../dosomething-mount` should contain the docroot.

### Build the app

From the original directory where you started Vagrant, now `vagrant ssh`.

__Do not built the app in /vagrant. This is the wrong place.__

Instead,

````
% cd /var/www/vagrant
% bin/ds build --install
````

...or however you want to run `bin/ds`.

### Workflow

Now you have two directories, with two different uses: 

* `dosomething` (Or whatever you called your GitHub repo when you cloned it): Use this to manage Vagrant.
* `dosomething-mount`: Use this to write your code, manage git, etc.
