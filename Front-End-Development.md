**Get ready to write some CSS.** Here's a crash course on front-end development at DoSomething.org:

## Components
### Neue (Pattern Library)
[Neue](http://www.github.com/dosomething/ds-neue) is our pattern library. We use it as a foundation for building consistent interfaces amongst all of our products. The latest version of Neue is included in the DoSomething app using Bower whenever your local environment is built (or whenever you run the `ds grunt` command).

You should be aware of the patterns available to you in Neue and reuse them whenever possible instead of re-inventing the wheel. You can browse the pattern library by going to [styleguide.dosomething.org](http://styleguide.dosomething.org).

### Paraneue
[Paraneue](http://www.github.com/dosomething/paraneue) is a Drupal base theme which pulls in styles from Neue. It also has the basic templates required to get a themed Drupal installation. It is imported by the `ds build` utility when setting up your local environment, and is accessible within the `html/profiles/dosomething/themes/dosomething/paraneue` directory. This directory is a separate git repo, and will not be tracked with the rest of your changes.

### Paraneue_DoSomething
**Paraneue_DoSomething** is our app-specific Drupal theme, and lives in `lib/templates/dosomething/paraneue_dosomething`. It contains all the styles, scripts, and templates that are specific to our website (such as campaign pages).

# Workflow
Running `ds grunt --watch` from within your Vagrant box will install dependencies, lint and compile SCSS and JavaScript, run JavaScript test suites, and watch for changes.

### SCSS Development
Each feature should live in its own partial in the `paraneue_dosomething/scss/feature` directory. Add your SCSS partial to `app.scss` to include it for compilation. You are able to use all the helper mixins and variables defined in the Neue [helpers](https://github.com/DoSomething/ds-neue/blob/dev/scss/helpers.scss) include.

We write our styles mobile first. This means that we write the base styles required for a mobile device, and then progressively layer additional styles onto the element using media queries. You can use the Bourbon `@include media { ... }` mixin with the variables `$tablet` or `$desktop` to fit to our breakpoints.

We use [Bourbon](http://bourbon.io/docs/) for common SCSS mix-ins, and [Bourbon Neat](http://neat.bourbon.io/docs/) to build our layouts using a semantic fluid grid.

### JavaScript development
We compile client-side modules using [Browserify](http://browserify.org). This lets us intelligently manage dependencies both with third-party code (installed and versioned using Bower) and our own codebase. You can include a dependency using Node-style `require` functions. For example:

```javascript
  var _ = require('underscore'); // bower package
  var abed = require('./Abed'); // local dependency (Abed.js)
  
  var template = _.template("<b><%- value %></b>");
  abed.say( template({value: 'cool cool cool'}) );
```

All client-side code should be written in an anonymous function to protect it from the outside world, and can `export` a public API or object to be consumed by the main `App.js` file.

# Code Guidelines
Be sure to follow our code guidelines for [SCSS](https://github.com/DoSomething/ds-neue/blob/dev/scss/README.md) and [JavaScript](https://github.com/DoSomething/ds-neue/blob/dev/js/README.md). The grunt task will attempt to automatically check your code for some common style issues, but it's ultimately your responsibility to write clean code.

## Name Spacing
All SCSS must be name spaced at the highest level of the template. For example, in `node--campaign.tpl.php` the first class of the first element in the template should be `c-wrapper`. Our global name spaces include but are not limited to `ds-…`, `js-…`, `modal-…`, `ie-…` and `hack-…` (to flag temporary overrides).

This allows one to safely nest simple class names under the name space to prevent global style declarations as we are currently compiling all SCSS into a single file. [For example](https://github.com/DoSomething/dosomething/blob/dev/lib/themes/dosomething/paraneue_dosomething/scss/feature/_campaign.scss), one might have the following on the campaign page:
```html
<section class="step">
  <h2 class="step-header">Section Header</h2>
  <section class="step-content">…</section>
</section>
```
None of these interior classes should be prefixed with the campaign prefix as they should only be selected as follows:
```scss
section.c-wrapper {
  .step-header { style: foo; }
  .step-content { style: foo; }
}
```