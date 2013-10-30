The dosomething repo's main branch is dev.

## Contributing

1.  Fork the dosomething repo.

2.  Clone your fork locally and make commits and pushes against it.  Add the main repo as an upstream remote to help you keep your fork up to date. (git remote add upstream git@github.com:DoSomething/dosomething.git)

3. Make sure your instance passes tests locally and you create new tests as necessary.

4. Open a pull request against the dev branch in the main repo. All pull requests should reference at least one open issue(s) that it fixes or addresses.  Pull requests which close out an issue [should do so within the description](https://github.com/blog/1506-closing-issues-via-pull-requests).

## Coding standards

The [Drupal coding standards](https://drupal.org/coding-standards) apply everywhere. Many editors have [helper plug-ins](http://realityloop.com/blog/2012/08/09/drupal-development-using-sublime-text-2-5-steps).

If those standards don't cover your situation, document additional standards in this wiki.

## Documentation

All modules and functions should include comments that document why and how the code is used.

Part of the workflow for implementing new features is creating an issue for each module and/or function that has been added/edited.  Because this documentation is included in the codebase, a pull request which adds documentation should reference the corresponding issue to resolve it.
