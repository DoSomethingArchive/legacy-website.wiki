How to build the internet.

## Production

Deployments are executed via Hubot script in Hipchat daily Monday through Thursday, around 4pm.

Each production deployment is a minor release.

## QA

The QA site is updated automatically every time code is pushed to the dev branch in the dosomething repo.

The QA database dis refreshed every morning with a backup from the staging server via Jenkins.

Todo: Building feature branches