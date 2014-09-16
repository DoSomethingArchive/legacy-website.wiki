#### What's this PR do?
- Adds execution conditions to custom shells scripts
- Significantly improves VM reprovisioning speed: **8 minutes 5 seconds** vs. **18 seconds**:

  ```
  Before:
  [Tue Sep 16 18:07:34 EEST 2014] [default] Provisioning with "salt"...
  [Tue Sep 16 18:15:39 EEST 2014] [default] Finished provisioning with "salt"

  After:
  [Tue Sep 16 18:48:27 EEST 2014] [default] Provisioning with "salt"...
  [Tue Sep 16 18:48:43 EEST 2014] [default] Finished provisioning with "salt"
  ```
- Fixes problem with multiple jenkins/solr/pear downloading every provision, example:

  ```
  vagrant@vagrant-ubuntu-precise-64:~$ ls /var/lib/tomcat7/webapps/
  jenkins  jenkins.war  jenkins.war.1  jenkins.war.2  jenkins.war.3  ROOT
  ```
- Makes vagrant provisioning testing actually possible

#### How should this be manually tested?
- Start new VMs: `vagrant up` [OR]
- Turn on existing vm: `vagrant up --provision` [OR]
- Execute on existing and running VM: `vagrant provision`

#### Any background context you want to provide?
- `pear-install.sh` is executed when PECL `uploadprogress` is not installed (`/etc/php5/cli/conf.d/uploadprogress.ini` is not present)
- `install-jenkins-tomcat.sh` is executed when `/var/lib/tomcat7/webapps/jenkins.war` is not present
- `install-solr-multicore.sh` is executed when `/opt/solr/solr.war` is not present