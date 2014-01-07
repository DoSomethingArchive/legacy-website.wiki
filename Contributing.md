You'll be making commits and pushes against your local fork.  **All work being done should correspond to an open Github issue(s).**

### Where to write code

You should be making changes within the `modules/dosomething` and `themes/dosomething` directories **in the root**, not within anywhere the `html` directory, which is not tracked by git.  
* The changes you make in these directories are applied to your localhost's expected module/theme subdirectories in `html `via symlinks in the [ds build script](https://github.com/DoSomething/dosomething/wiki/Building-your-local-environment#ds-script).

### Using git rebase to keep up to date

* Add the main repo as an upstream remote to keep your fork up to date.
    * `git remote add upstream git@github.com:DoSomething/dosomething.git`

* Regularly rebase upstream to keep up to date:
    * `git fetch upstream`

From github.com:DoSomething/dosomething
* * [new branch]      dev        -> upstream/dev*
* * [new branch]      gh-pages   -> upstream/gh-pages*
* * [new branch]      linting    -> upstream/linting*

    * `git rebase upstream/dev`
    * `git push origin dev`

### Writing SimpleTests

Make sure your instance passes tests locally and you create new tests for each function you write.

* Write your functions knowing each function should have a unit test associated with it.  
    * Split your code out into smaller functions to easily write unit tests for each function.

### Coder

Your code must pass the standards set by the [Coder module](https://drupal.org/project/coder).  Assuming that your site instance is already built, there are several ways to confirm that your code passes:

1. From the command line, run `codercs YOURFILE`.  This will run PHP CodeSniffer with the Drupal standards and return a text table of results.

2. Visit [http://localhost:8888/admin/config/development/coder](http://localhost:8888/admin/config/development/coder) and run tests through the UI.

All code will also be analyzed and judged when a new pull request is opened.  The hook system will automatically post inline comments to your pull request if there is something wrong.

### Open pull request against `dosomething/dev`

When your changes are ready to go, open a pull request against the dev branch in the main repo. 
* All pull requests should reference at least one open issue(s) that it fixes or addresses.  
* Pull requests which close out an issue [should do so within the description](https://github.com/blog/1506-closing-issues-via-pull-requests).

## Coding standards

The [Drupal coding standards](https://drupal.org/coding-standards) apply everywhere. Many editors have [helper plug-ins](http://realityloop.com/blog/2012/08/09/drupal-development-using-sublime-text-2-5-steps).

If those standards don't cover your situation, document additional standards in this wiki.

### Documentation

All modules and functions should include comments that document why and how the code is used, as per [Drupal's API documentation standards](https://drupal.org/coding-standards/docs).

Every new feature should have an issue for writing documentation for the work done.  Because this documentation is included in the comments of the codebase, the pull request which adds the documentation should reference the corresponding issue to resolve it.