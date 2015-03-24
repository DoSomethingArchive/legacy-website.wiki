### Drush

To run drush commands, you must be within the Vagrant instance, and in the webroot:

`cd /var/www/dev.dosomething.org/html`

### MySQL

To run MySQL, you must do so as root:

````
mysql -uroot
USE dosomething;
SHOW TABLES;
````

If you're feeling drush-y:

````
cd /var/www/dev.dosomething.org/html
drush sql-cli
````

Additionally, you can connect with sql pro or other sql tools with credentials:

* MySQL Host: dev.dosomething.org
* Username: root
* Password: (none)
* Database: dosomething
* Port: 3306
* SSH Host: dev.dosomething.org
* SSH User: dosomething
* SSH Password: dosomething
* SSH Port: 2222

![sql-pro-details](https://cloud.githubusercontent.com/assets/672669/6697356/aa65b3a4-ccf8-11e4-9844-d9fb2cf8e798.png)
