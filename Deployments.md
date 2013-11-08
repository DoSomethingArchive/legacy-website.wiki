Capistrano is a "remote multi-server automation tool", written in Ruby, that we use to deploy our code to QA and production.  Capistrano can and does handle several different servers and custom configuration per environment.

## How it works
Capistrano is a simple Ruby gem that can be installed by running `bundle install` from the root of this repository (accessible through the `Gemfile`).  After capistrano is installed, the `cap` command becomes immediately available with the following commands:

```
cap qa build:pull
cap production deploy
```

# Environments

Capistrano relies on different environments/"stages" to deploy to different targets.  There are three very important files that make qa building and production deploying possible:

* `config/deploy.rb` - Handles the basic capistrano configuration.  Sets up the basic deployment settings including Git, server login, ssh forward agent, and [deploy variables](#deployment-variables).
* `config/deploy/production.rb` - Handles basic production deployment settings, including user, password, gateway and port.
* `config/deploy/qa.rb` - Handles basic qa deployment settings, including user, password and server.  Also handles the QA pull, which runs the following:

```
git stash && git pull --rebase && git stash pop
drush updb -y
drush cc all
```

## <a name="deployment-variables" id="deployment-variables"></a>Deployment variables
Our capistrano config requires a `config/deploy_vars.yml` file.  That file is a YAML file with the following syntax:

```
default:
  user: "DEFAULT_USER"
  password: "DEFAULT_PASSWD"
  scm_user: "YOUR_GIT_EMAIL"
  scm_pass: "YOUR_GIT_PASS"

qa:
  user: "QA_USER"
  password: "QA_PASS"
  branch: 'QA_BRANCH'
  servers:
    - "QA_SERVER"
  deploy_to: 'QA_DEPLOY_TO_LOCATION'
  gateway: 'QA_GATEWAY'
  port: 'QA_PORT'

production:
  servers:
    - "PRODUCTION_SERVERS"
  branch: 'PRODUCTION_BRANCH'
  deploy_to: 'PRODUCTION_DEPLOY_TO'
  gateway: 'PRODUCTION_GATEWAY'
  port: 'PRODUCTION_PORT'
```

Please see Michael for a complete version of this file.