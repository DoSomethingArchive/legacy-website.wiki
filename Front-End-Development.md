**Get ready to write some CSS.** Here's a crash course on front-end development at DoSomething.org:

 - [Components](#components): an overview of our front-end architecture
 - [Workflow](#workflow): how to start contributing changes on the front-end
 - [Code Guidelines](#code-guidelines): guidelines for writing clean, consistent code

### Bookmarklets!
We currently have two bookmarklets for **Fender Funtime**™:
- [grid layout visualizer](http://styleguide.dosomething.org/#layout)

<a class="minibutton" href="javascript:(function() { jQuery('#admin-menu, .admin--tabs').hide(); jQuery('body').attr('style', 'margin-top: 0 !important;'); })();">Hide Admin</a>


## Components
### Neue (Pattern Library)
[Neue](http://www.github.com/dosomething/ds-neue) is our pattern library. We use it as a foundation for building consistent interfaces amongst all of our products. The latest version of Neue is included in the DoSomething app using Bower whenever your local environment is built (or whenever you run the `ds grunt` command).

You should be aware of the patterns available to you in Neue and reuse them whenever possible instead of re-inventing the wheel. You can browse the pattern library by going to [styleguide.dosomething.org](http://styleguide.dosomething.org).

### Paraneue
[Paraneue](http://www.github.com/dosomething/paraneue) is a Drupal base theme which pulls in styles from Neue. It also has the basic templates required to get a themed Drupal installation. It is imported by the `ds build` utility when setting up your local environment, and is accessible within the `html/profiles/dosomething/themes/dosomething/paraneue` directory. This directory is a separate git repository, and will not be tracked with the rest of your changes.

Paraneue can be updated manually by running `git pull` from the Paraneue directory in `/html/profiles/dosomething/themes/dosomething/paraneue`.

### Paraneue_DoSomething
**Paraneue_DoSomething** is our app-specific Drupal theme, and lives in `lib/themes/dosomething/paraneue_dosomething`. It contains all the styles, scripts, and templates that are specific to our website (such as campaign pages).

# Workflow
Running `ds grunt --watch` from the /vagrant directory within your Vagrant box will install dependencies, lint and compile SCSS and JavaScript, run JavaScript test suites, and watch for changes.

### SCSS Development
Neue's [helper mix-ins and variables](https://github.com/DoSomething/ds-neue/blob/dev/scss/helpers.scss) are available for your use when theming, including [Bourbon](http://bourbon.io/docs/) and [Bourbon Neat](http://neat.bourbon.io/docs/) mixins.

Each "feature" should live in its own partial in the `paraneue_dosomething/scss/feature` directory. A feature refers to a specific section of the site, like campaigns or the auth flow. In many cases, these will be the node type of the page you're looking to theme.

Add your SCSS partial to `app.scss` to include it for compilation. Optionally, you may also want to have a subfolder with partials to better organize styles for more complicated features (such as the campaigns template). If so, be sure to import all these partials in `app.scss` as well.

We write our styles mobile-first. This means that we write the base styles required for a mobile device, and then progressively layer additional styles onto the element using media queries. You can use the Bourbon Neat [media mix-in](http://neat.bourbon.io/docs/#media) with the variables `$tablet` or `$desktop` to fit to our breakpoints. For more on layout see the [layout section](https://github.com/DoSomething/dosomething/wiki/Front-End-Development#wiki-layout) below.

### JavaScript development
We compile client-side modules using [Browserify](http://browserify.org). This lets us intelligently manage dependencies both with third-party code (installed and versioned using Bower) and our own codebase. You can include a dependency using Node-style `require` functions. For example:

```javascript
  var _ = require('underscore'); // bower package
  var abed = require('./Abed'); // local dependency (Abed.js)
  
  var template = _.template("<b><%- value %></b>");
  abed.say( template({value: 'cool cool cool'}) );
```

All client-side code should be written in an anonymous function to protect it from the outside world, and can `export` a public API or object to be consumed by the main `app.js` file.

# Code Guidelines
Be sure to follow our code guidelines for [SCSS](https://github.com/DoSomething/ds-neue/blob/dev/scss/README.md) and [JavaScript](https://github.com/DoSomething/ds-neue/blob/dev/js/README.md). The Grunt task will attempt to automatically check your code for some common style issues, but it's ultimately your responsibility to write clean code.

### Namespacing
All SCSS must be namespaced at the highest level of the template with two hyphens. For example, in `node--campaign.tpl.php` the first class of the first element in the template should be `campaign--wrapper`.

This allows us to safely nest classes under the namespace without worrying about naming collisions. [For example](https://github.com/DoSomething/dosomething/blob/dev/lib/themes/dosomething/paraneue_dosomething/scss/feature/_campaign.scss), one might have the following on the campaign page:
```html
<section class="step">
  <h2 class="step-header">Section Header</h2>
  <section class="step-content">…</section>
</section>
```
None of these interior classes should be prefixed with the campaign prefix as they should only be selected as follows:
```scss
.campaign--wrapper {
  // ...
  .step-header { style: foo; }
  .step-content { style: foo; }
  // ...
}
```

### Layout
#### General Use
Our grid system is powered by [Bourbon Neat](http://neat.bourbon.io/), a lightweight set of SCSS mix-ins built by the talented people over at Thoughtbot. In keeping with our design methodology, all media queries are defined according to Mobile First. This means that devices with smaller screens will experience full-width columns by default as media queries should be triggered on these screens. This is achieved by specifying a `min-width` on the first break point. Our breakpoints can be found in [_grid-settings.scss](https://github.com/DoSomething/ds-neue/blob/dev/scss/globals/_grid-settings.scss).

Layout styles should be applied to wrapper-level elements and elements given classes suffixed with `-column`. These layout-specific classes should not have many styles, if any, applied to them other than the mixin directive.

#### Campaign Styling
With our campaigns in specific, you'll notice a lot of full-width treatments applied to various elements throughout the page. In order to achieve this, apply a padding mixin to all indented elements. This allows all other elements to stretch happily to the full-width of their parent element.

For the hero image section a second wrapper is applied to prevent white gutters from being seen on 13" monitors of average resolution (1440x900). This wrapper receives a wider max-width. Internally, the same layout grid is applied to the interior wrapper.