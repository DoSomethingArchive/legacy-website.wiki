**Get ready to write some CSS.** Here's a crash course on front-end development at DoSomething.org:

 - [Components](#components): an overview of our front-end architecture
 - [Workflow](#workflow): how to start contributing changes on the front-end
 - [Code Guidelines](#code-guidelines): guidelines for writing clean, consistent code

## Components
### Neue (Pattern Library)
[Neue](http://www.github.com/dosomething/ds-neue) is our pattern library. We use it as a foundation for building consistent interfaces amongst all of our products. The latest version of Neue is included in the DoSomething app using [Bower](http://bower.io/) whenever your local environment is built (or whenever you run the `ds grunt` command).

You should be aware of the patterns available to you in Neue and reuse them whenever possible instead of re-inventing the wheel. You can browse the pattern library by going to [neue.dosomething.org](http://neue.dosomething.org).

### Paraneue
**Paraneue** is our app-specific Drupal theme. It lives in `lib/themes/dosomething/paraneue_dosomething`. It contains all the styles, scripts, and templates that are specific to the main Drupal site.

# Workflow
Running `ds grunt --watch` from the /vagrant directory within your Vagrant box will install dependencies, lint and compile SCSS and JavaScript, run JavaScript unit tests, and watch for changes.

### SCSS Development
Neue's [helper mix-ins and variables](https://github.com/DoSomething/neue/blob/dev/scss/helpers.scss) are available for your use when theming, including [Bourbon](http://bourbon.io/docs/) and [Bourbon Neat](http://neat.bourbon.io/docs/) mixins.

Each "feature" should live in its own partial in the `paraneue_dosomething/scss/content` directory. A feature refers to a specific section of the site, like campaigns or the auth flow. In many cases, these  will be the node type of the page you're looking to theme. Be sure to add your SCSS partial to `app.scss` to include it for compilation.

We write our styles mobile-first. This means that we write the base styles required for a mobile device, and then progressively layer additional styles onto the element using media queries. You can use the Bourbon Neat [media mix-in](http://neat.bourbon.io/docs/#media) with the variables `$tablet` or `$desktop` to fit to our breakpoints.

### JavaScript development
We compile client-side modules using [RequireJS](http://requirejs.org). This lets us intelligently manage dependencies both with third-party code (installed and versioned using Bower) and our own codebase. We include dependencies using CommonJS-style `require` functions. For example:

```javascript
 define(function(require) {
  var _ = require('underscore'); // named package
  var abed = require('./Abed'); // local dependency (Abed.js)
  
  var template = _.template("<b><%- value %></b>");
  abed.say( template({value: 'cool cool cool'}) );
 });
```

Named packages can be defined in [main.js](https://github.com/DoSomething/dosomething/blob/dev/lib/themes/dosomething/paraneue_dosomething/js/main.js) using the `paths` and `shim` configuration objects. You can return a function or object from your module to export code for other modules to consume.

# Code Guidelines
Be sure to follow our code guidelines for [SCSS](https://github.com/DoSomething/neue/blob/dev/scss/README.md) and [JavaScript](https://github.com/DoSomething/neue/blob/dev/js/README.md). The Grunt task will attempt to automatically check your code for some common style issues, but it's ultimately your responsibility to write clean code.