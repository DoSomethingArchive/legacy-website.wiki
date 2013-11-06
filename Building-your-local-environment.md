DoSomething uses Salty [Vagrant](http://docs-v1.vagrantup.com/v1/docs/getting-started/) for our development box.

To get started, please confirm that you have [Vagrant](http://docs-v1.vagrantup.com/v1/docs/getting-started/) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads) installed.  For more information, go to https://www.virtualbox.org/wiki/Downloads.

1. Fork the dosomething repo.  The dosomething repo's main branch is dev.

2. Clone your fork locally.

3. To start up your environment,  run `vagrant up` from the application directory.  It will take some time to set everything up. 

4. When `vagrant up` is complete, run `vagrant ssh`.  This will take you into the mounted application.

Your environment will be available at localhost:8888.

If you see a "Not Found" error, run the following from `/vagrant`: `sh ds build --install`.  The ds.sh script will build your local environment using the [DoSomething installation profile](https://github.com/DoSomething/dosomething/wiki/DoSomething-Profile).

Change to the `/vagrant/html` directory (`cd /vagrant/html` after running `vagrant ssh`) to edit your files.
