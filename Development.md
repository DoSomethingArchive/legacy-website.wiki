The dosomething repo's main branch is dev.

## Building your local environment

DoSomething uses Salty [Vagrant](http://docs-v1.vagrantup.com/v1/docs/getting-started/) for our development box.

To get started, please confirm that you have [Vagrant](http://docs-v1.vagrantup.com/v1/docs/getting-started/) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads) installed.  For more information, go to https://www.virtualbox.org/wiki/Downloads.

1. Fork the dosomething repo.

2. Clone your fork locally.

3. To start up your environment,  run `vagrant up` from the application directory.  It will take some time to set everything up. 

4. When `vagrant up` is complete, run `vagrant ssh`.  This will take you into the mounted application.

Your environment will be available at localhost:8888.

If you see a "Not Found" error, run the following from `/vagrant`: `sh build.sh`.  The build.sh script will build your local environment using the [DoSomething installation profile](https://github.com/DoSomething/dosomething/wiki/DoSomething-Profile).

Change to the `/vagrant/html` directory (`cd /vagrant/html` after running `vagrant ssh`) to edit your files.

## Contributing

You'll be making commits and pushes against your local fork.  **All work being done should correspond to an open Github issue(s).**

* Add the main repo as an upstream remote to keep your fork up to date.
    * `git remote add upstream git@github.com:DoSomething/dosomething.git`

* Regularly rebase upstream to keep up to date:
    * `git fetch`
    * `git rebase upstream/dev`
    * `git push origin dev`

Make sure your instance passes tests locally and you create new tests for each function you write.  
* Write your functions knowing each function should have a unit test associated with it.  
    * Split your code out into smaller functions to easily write unit tests for each function.

Lastly, make sure your changes pass [Coder](https://drupal.org/project/coder).

When your changes are ready to go, open a pull request against the dev branch in the main repo. 
* All pull requests should reference at least one open issue(s) that it fixes or addresses.  
* Pull requests which close out an issue [should do so within the description](https://github.com/blog/1506-closing-issues-via-pull-requests).

## Coding standards

The [Drupal coding standards](https://drupal.org/coding-standards) apply everywhere. Many editors have [helper plug-ins](http://realityloop.com/blog/2012/08/09/drupal-development-using-sublime-text-2-5-steps).

If those standards don't cover your situation, document additional standards in this wiki.

### Documentation

All modules and functions should include comments that document why and how the code is used, as per [Drupal's API documentation standards](https://drupal.org/coding-standards/docs).

Every new feature should have an issue for writing documentation for the work done.  Because this documentation is included in the comments of the codebase, the pull request which adds the documentation should reference the corresponding issue to resolve it.