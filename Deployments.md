## Deployments

Deployments are handled by [Capistrano](http://capistranorb.com/).  Capistrano allows us to run tasks on remote servers trigged by a cli command.  This means we can deploy to any of our application servers directly from the command line.  The basic workflow is as follows:

![](https://s3.amazonaws.com/uploads.hipchat.com/34218/233906/2RG7UlnX945lyfo/Deployment%20Workflow%20-%20Capistrano%20Basic.png)

### Jenkins & Hubot
To make things easier, deployments have been abstracted into a [Jenkins Job](http://admin.dosomething.org/jenkins/job/Beta-Deploy/) and a custom [Hubot script](https://github.com/DoSomething/hubot-george), which allows developers to run deployments directly from our chat channel.  The workflow:

![](https://s3.amazonaws.com/uploads.hipchat.com/34218/233906/o6RSrEEs1q09Imp/Deployment%20Workflow%20-%20New%20Page.png)

### Deploying with Hubot
After [creating a release](https://github.com/DoSomething/dosomething/wiki/Releases) use the following commands to deploy:

**Usage**
`@george deploy (staging|production|intl-prod|intl-qa) (version)`

**Example**
`@george deploy staging v0.3.10`

**International Example**
`@george deploy [intl-prod|intl-qa] v0.3.10`