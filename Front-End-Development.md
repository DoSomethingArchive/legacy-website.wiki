**Get ready to write some CSS.** Here's a crash course on contributing to the front-end of DoSomething.org. Be sure to check out our [JavaScript](https://github.com/DoSomething/code-style/tree/master/javascript) and [SCSS](https://github.com/DoSomething/code-style/tree/master/scss) code style guides as well.

## Components
[Forge](http://www.github.com/dosomething/forge) is our pattern library. We use it as a foundation for building consistent interfaces amongst all of our products. The latest version of Forge is included in the DoSomething app using [NPM](http://npmjs.com/) whenever your local environment is built.

You should be aware of the patterns available to you in Forge and reuse them whenever possible instead of re-inventing the wheel. You can browse the pattern library by going to [forge.dosomething.org](http://forge.dosomething.org).

**Paraneue** is our app-specific Drupal theme. It lives in `lib/themes/dosomething/paraneue_dosomething`. It contains all the styles, scripts, and templates that are specific to the main Drupal site.

# Workflow
Running `ds assets --watch` from within your Vagrant box will install dependencies, compile stylesheets and scripts, and watch for changes to re-build on demand.

If you want to make a production build (with minified code), run `ds assets`.

### SCSS Development
Forge's helper mix-ins and variables are available for your use when theming. We also use [Suzy](http://susy.oddbird.net) to make building layouts on a fluid grid easy.

Each "feature" should live in its own partial in the `paraneue_dosomething/scss/content` directory. A feature refers to a specific section of the site, like campaigns or the auth flow. In many cases, these  will be the node type of the page you're looking to theme. Be sure to add your SCSS partial to `app.scss` to include it for compilation.

We write our styles mobile-first. This means that we write the base styles required for a mobile device, and then progressively layer additional styles onto the element using media queries. You can use the [media mix-in](https://github.com/DoSomething/forge/blob/b309117978cdc199168a6d379b567b97ec5637da/scss/_utilities/_mixins.scss#L23-L28) to fit to [our breakpoints](https://github.com/DoSomething/forge/blob/dev/scss/_utilities/_variables.scss).

### JavaScript development
We compile client-side modules using [Webpack](http://webpack.github.io). This lets us intelligently manage dependencies both with third-party code (installed and versioned using NPM) and our own codebase. 
