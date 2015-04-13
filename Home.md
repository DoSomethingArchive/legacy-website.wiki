Welcome to the wiki for the dosomething repo.

* [Building your local environment SSHFS](https://github.com/DoSomething/dosomething/wiki/Building-your-local-environment-(SSHFS)) or
* [Building your local environment NFS](https://github.com/DoSomething/dosomething/wiki/Building-your-local-environment-(NFS))
    * [Environment breaking changes](https://github.com/DoSomething/dosomething/wiki/Environment-breaking-changes)
    * [Troubleshooting your local](https://github.com/DoSomething/dosomething/wiki/Troubleshooting-your-local-environment)
    * [Front-End Development](https://github.com/DoSomething/dosomething/wiki/Front-End-Development)
    * [Back-End Development](https://github.com/DoSomething/dosomething/wiki/Backend-Development)
* [Contributing](https://github.com/DoSomething/dosomething/wiki/Contributing)
  * [Debugging with XDebug](/DoSomething/dosomething/wiki/Debugging-with-Xdebug)
* [DoSomething Installation Profile](https://github.com/DoSomething/dosomething/wiki/DoSomething-Profile)
    * [Contrib](https://github.com/DoSomething/dosomething/wiki/Contrib-modules)
    * [DoSomething code](https://github.com/DoSomething/dosomething/wiki/DoSomething-code)
    * [Localization Guidelines](/DoSomething/dosomething/wiki/Localization-Guidelines)
* [Deployments](https://github.com/DoSomething/dosomething/wiki/Deployments)
* [Testing](https://github.com/DoSomething/dosomething/wiki/Testing)
* Content Management
  * [Campaigns Guide](/DoSomething/dosomething/wiki/Campaigns-Guide)
  * [Site Admin Guide](/DoSomething/dosomething/wiki/Site-Guide)
  * [Theme Translation Guide](/DoSomething/dosomething/wiki/Theme-Translation-Guide)
* External Systems
  * [Message Broker](https://github.com/DoSomething/message-broker/wiki)

## Releases

See [Releases](https://github.com/DoSomething/dosomething/wiki/Releases)

### Versioning

See [Releases](https://github.com/DoSomething/dosomething/wiki/Releases)

### Issues

Issues (as in Github issues) should be used for actionable tasks only.  If you're writing code, there should be [a corresponding issue](https://github.com/DoSomething/dosomething/wiki/Development#contributing) to whatever you're working on marked with an appropriate label.

A task like "figure out caching strategy" is too broad to create an issue for, it should exist as part of a milestone description.  Discussions around it should live outside of the repo via Trello cards.

### Issue Labels
Labels allow developers and project managers to filter open issues. Along with labels, filtering by [Milestone](https://github.com/DoSomething/dosomething/issues/milestones) will help to differentiate upcoming work from the [backlog](https://github.com/DoSomething/dosomething/issues?milestone=5&state=open).

- **fender**/**bender** — tags work for either front-end or back-end
- **blocker** – issue that is preventing project progress
- **bug** - issue or problem with existing feature
- **refactor** - existing feature in need of refactoring (technical debt flag)
- **specialist guild** - bug flagged by the Specialist Guild (should be tracked in Trello)

## Documentation

* Module and theme specific documentation should be documented via [Doxygen comments within the files they document](https://github.com/DoSomething/dosomething/wiki/Development#documentation).  
    * These comments are compiled into documentation reference files which can be found at http://dosomething.github.io/dosomething/files.html.
       * Compilation happens through the [Doxygen](http://qa.dosomething.org:8080/view/DoSomething%20v2/job/Doxygen/) job on Jenkins, which is in turn triggered by the [Pull](http://qa.dosomething.org:8080/view/DoSomething%20v2/job/Pull/) job after every commit to the `dev` branch.

* Internal infrastructure, such as info about our QA or production environment, should be documented in the DoSomething Tech Wiki.

* [Some pull requests are worth remembering](https://github.com/DoSomething/dosomething/wiki/Memorable-Pull-Requests).

* This wiki is for documenting:
    * Site architecture
    * Development process