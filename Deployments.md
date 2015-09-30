## Deployments

## Environments 
These are the environments used by the dev team

![](http://i.imgur.com/zAwamtc.png)

#### Staging
The default place changes from dev branch are pushed to and tested. Thorough testing should be completed on staging before pushing to production. Staging can be accessed by two different URL's depending on the use case you're trying to test.

* If you need a Fastly layer, or just want to do general testing, use [staging.dosomething.org](staging.dosomething.org)
* If you need origin behavior, use [staging.beta.dosomething.org](staging.beta.dosomething.org)

#### Thor
Thor is currently the hub of all potentially :boom: global work, and in the future other branches which could go :boom:. Thor has a Fastly layer attached, and can be accessed via [thor.dosomething.org](thor.dosomething.org)

#### Prod
Or "production", "www", all of the magical things happen here. 

#### International Environments _Old_
Documenting because they're still live. Affiliate sites each have there own site (eg: ca.dosomething.org) which require there own deployments. These are being phased out as we work on global 1.0 and beyond.  

## Deploying via Hubot
All deploys can be started by Hubot in the &#35global Slack channel. 

#### Deploying to Thor
```@george deploy thor <branch>```

For example, `@george deploy thor global`

#### Deploying to Staging
* First grab the version of Phoenix `@george version phoenix`
* Next, increment the version up and release it `@george release phoenix v<version number>`
* Finally, deploy it! `@george deploy staging v<version>`

#### Deploying to prod
* Just deploy the current version on staging with ```@george deploy production v<version>```

***

## Archiving 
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