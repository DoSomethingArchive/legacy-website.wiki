Vagrant box (>= [v1.0.0.rc2](https://github.com/DoSomething/vagrant-platform/releases/tag/v1.0.0.rc2)) is shipped with pre-configured php5-xdebug package which allows you to debug your code using [IDEs compatible with DBGp protocol](http://xdebug.org/docs/remote).

In this article explained how to connect Sublime Text to remote Xdebug, but most steps are general for any IDE.

### Install IDE debug client
If your IDE is not bundled with DBGp-compatible debugger, install it.  
For Sublime text, you'll need [Xdebug Client](https://packagecontrol.io/packages/Xdebug%20Client) package.

### Setup the client
Edit the project, corresponding to `dosomething-mount` folder:

#### Set IDE key
IDE key inside the box is set to `vagrant`. Make sure your project uses same Xdebug key to communicate with it.  
In Sublime text, [edit the project](https://www.sublimetext.com/docs/3/projects.html):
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