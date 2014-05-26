### Vagrant ssh-fs: Good times

Vagrant's native file mount is slow. So is NFS (although it's a wee bit better). The best way to make Drupal run much faster is to run the code base inside Vagrant's native file system.

There's a Vagrant plugin that can then mount that Vagrant-native directory to your host machine, so you can still work with the files directly.

**We will eventually get this configured in Salt. Until then, follow these steps:**

* `vagrant plugin install vagrant-sshfs`
* `vagrant up`
  * If you see `sshfs` errors:
```
No such file or directory - sshfs (Errno::ENOENT) from /Users/darrenlee/.vagrant.d/gems/gems/vagrant-sshfs-0.0.4/lib/vagrant-sshfs/actions.rb:14:in `block in mount!' from /Users/darrenlee/.vagrant.d/gems/gems/vagrant-sshfs-0.0.4/lib/vagrant-sshfs/actions.rb:12:in `each' from /Users/darrenlee/.vagrant.d/gems/gems/vagrant-sshfs-0.0.4/lib/vagrant-sshfs/actions.rb:12:in `mount!'
...
```
  Make sure `sshfs` is installed. 
```
$ sshfs
-bash: sshfs: command not found
```
   On OSX installation: `$ brew install sshfs`
* `vagrant ssh`
* Copy the whole file system mounted at `vagrant` somewhere else, for instance:

`% sudo tar czf /var/www/vagrant.tgz /vagrant`

`% cd /var/www`

`% sudo tar xzf vagrant.tgz`

`% sudo chown -R vagrant:vagrant vagrant`

* `/var/www/vagrant/html` is now your docroot, so you need to edit httpd's vhosts files (`/etc/apache2/sites-available/default` and `/etc/apache2/sites-available/default-ssl`) so that the two lines that refer to the docroot are updated:

`DocumentRoot /var/www/vagrant/html`

`<Directory /var/www/vagrant/html/>`

* Test that this is loading: `sudo service apache2 restart` and load in a browser.

* Now, edit `/vagrant/Vagrantfile` so that this new directory is available on your local machine:

````
Vagrant.configure("2") do |config|
  config.sshfs.paths = { "/var/www/vagrant" => "/path/to/my/local/mount" }
end
````

* Note that `/path/to/my/local/mount` should not exist yet.
* `vagrant halt ; vagrant up`
* Verify that you can access the file mount now at `/path/to/my/local/mount`.