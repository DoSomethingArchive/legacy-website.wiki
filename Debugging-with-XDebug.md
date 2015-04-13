Vagrant box (>= [v1.0.0.rc2](https://github.com/DoSomething/vagrant-platform/releases/tag/v1.0.0.rc2)) is shipped with pre-configured php5-xdebug package which allows you to debug your code using [IDEs compatible with DBGp protocol](http://xdebug.org/docs/remote).

In this article explained how to connect Sublime Text to remote Xdebug, but most steps are general for any IDE.

### Install IDE debug client
If your IDE is not bundled with DBGp-compatible debugger, install it.  
For Sublime Text, you'll need [Xdebug Client](https://packagecontrol.io/packages/Xdebug%20Client) package.

### Setup the client
Edit the project, corresponding to `dosomething-mount` folder. You'll need set two things in your IDE:

##### 1. Set IDE key
IDE key inside the box is set to `vagrant`. Make sure your project uses same Xdebug key to communicate with it.  
In Sublime Text, [edit the project](https://www.sublimetext.com/docs/3/projects.html):
- Into `"settings"` section, add `"vagrant"` array and set `"ide_key": "vagrant"` inside it:

```json
{
  "settings":
  {
    "xdebug": {
      "ide_key": "vagrant",
    }
  }
}
```

##### 2. Map the folders
Xdebug needs to know how files and folders on your drive correspond with same files and folders inside Vagrant.  
In Sublime Text, you can set it in the same `"xdebug"` section, where you set your `"ide_key"`. Let's assume, you have your project located in `/Users/sergii/Development/dosomething-mount/`:

```json
{
  "settings":
  {
    "xdebug": {
      "ide_key": "vagrant",
      "path_mapping": {
        "/var/www/dev.dosomething.org/html": "/Users/sergii/Development/dosomething-mount/html",
        "/var/www/dev.dosomething.org/lib/modules/dosomething": "/Users/sergii/Development/dosomething-mount/lib/modules/dosomething",
      },
    }
  }
}
```

### Debug
