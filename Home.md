Welcome to the wiki for the dosomething repo.

* [Building your local environment](https://github.com/DoSomething/dosomething/wiki/Building-your-local-environment)
* [Contributing](https://github.com/DoSomething/dosomething/wiki/Contributing)
* [DoSomething Installation Profile](https://github.com/DoSomething/dosomething/wiki/DoSomething-Profile)
    * [Contrib modules](https://github.com/DoSomething/dosomething/wiki/Contrib-modules)
    * [DoSomething modules](https://github.com/DoSomething/dosomething/wiki/DoSomething-modules)

## Releases

The 1.0.0 release will be a fully functional Drupal instance using the "dosomething" repo, and no longer using any code from the legacy "DoSomething-7.x" repo.

### Versioning

The 1st digit is the big one.  Once we get to 1.0.0, we can determine what 2.0.0 will be.

The 2nd digit indicates a feature release, where a new feature / functionality set has been added.  Each feature release corresponds to a Github milestone.

The 3rd digit is a minor release, for everytime we push code.

### Issues

Issues (as in Github issues) should be used for actionable tasks only.  If you're writing code, there should be [a corresponding issue](https://github.com/DoSomething/dosomething/wiki/Development#contributing) to whatever you're working on.

A task like "figure out caching strategy" is too broad to create an issue for, it should exist as part of a milestone description.


## Documentation

* Module and theme specific documentation should be documented via [block comments within the files they document](https://github.com/DoSomething/dosomething/wiki/Development#documentation).

* Internal infrastructure, such as info about our QA or production environment, should be documented in the DoSomething Tech Wiki.

* This wiki is for documentating:
    * Site architecture
    * Development process

### Todo

Items we need documentation for:

* Big picture of how deployment works.  Do we run the build script?  See [#77](https://github.com/DoSomething/dosomething/issues/77)