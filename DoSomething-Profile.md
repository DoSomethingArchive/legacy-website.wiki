The dosomething repo includes a Dosomething installation profile.  This is the installation profile that is executed when running the build.sh script, which runs `drush make build-dosomething.make`. 

The dosomething repo include any Drupal core or contrib code, but instead includes make files which are run by the build-dosomething.make file:

* **drupal-org-core.make** -- Identifies the version of core to download.  Also should include any core patches to download as well.  This list should be kept to date in the [Contrib](https://github.com/DoSomething/dosomething/wiki/Contrib) wiki, along with any notes for why we need the module.

* **drupal-org.make** -- Lists the contrib modules, libraries, and themes to download, and also lists any patches to download.  This file also defines what folder the modules should be placed into, in our instance it's "contrib".  This is to make it easier to locate the custom dosomething modules, our modules directory will have 2 folders: contrib and dosomething.

This implementation keeps our commits focused on changes to our custom dosomething modules and themes, as we will only simply be tracking version numbers of core/contrib code, and not the actual core/contrib code file changes.  You'll notice that if you make changes to any of the contrib modules in the modules/contrib folder (which you should never do, bad bad bad), but if you do, the changes will not be tracked in git.

## Build

Running build.sh will create a html directory in the working folder.  This is the root directory of your localhost:888, and it's the actual Drupal codebase which is downloaded from drupal.org when the make files are run, including the contrib modules defined in the drupal-org.make file.

The non-core modules, themes, and libraries will be found in the html/profiles/dosomething directory.  The "html/profiles/dosomething/modules/dosomething" directory is a symlink to the root directory "modules/dosomething", as is the corresponding themes directory (See #51)

## Upgrades

There should be an issue created for each contrib module (or core) update that needs to be made to the codebase.  A pull request that makes the update should close the open issue in its description.

### Core
To upgrade core, the version number should be changed in the drupal-org-core.make file.  Core patches will also be added to this file as well.

### Contrib
To upgrade contrib modules or themes, the version number should be updated in the drupal-org.make file.  Patches for individual modules should also be placed into the file as well.

If we need to patch a contrib module, we need to post the patch to the corresponding issue on the module's drupal.org project page, and then link to the patch in the make file.

### Testing
To test locally, instead of running the build file, you'll need to upgrade core or the contrib module locally first via `drush dl`, before committing any changes to the make files.  If all looks good, then make the change to the version number in the .make file, and open a pull request.


## Todo

* How to build without doing a site-install
* How deployment works