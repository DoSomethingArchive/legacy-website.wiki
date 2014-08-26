Our awesome international partners speak many languages. So should DoSomething templates and JavaScripts.

## PHP Templates
All strings in PHP-based templates **must** be wrapped into [`t()`](https://api.drupal.org/api/drupal/includes%21bootstrap.inc/function/t/7) function:
```php
<?php print t('Edit Profile'); ?>
```

### Usage Examples

PR [#2878](/DoSomething/dosomething/pull/2878) replaces all hardcoded strings of Pareneue theme with [`t()`](https://api.drupal.org/api/drupal/includes%21bootstrap.inc/function/t/7) wrapper.

1. [Hardcoded string](https://github.com/DoSomething/dosomething/pull/2878/files#diff-6bbef89d5d872f3c0a7f18a3bd7e3fe8L17)

   ```diff
   - Edit Profile
   + <?php print t('Edit Profile'); ?>
   ```
2. [Hardcoded string with variables](/DoSomething/dosomething/pull/2878/files#diff-5378ee17ee4c530d515012fe4a9ee321L44)

   ```diff
   - Hey, <?php print $user_account['first_name']; ?>!
   + <?php print t("Hey, @name!", array("@name" => $user_account['first_name'])); ?>
   ```
   In this case `@name` is just a placeholder for variable `$user_account['first_name']`, so actual `$user_account['first_name']` value doesn't get translated.

### Placeholders
There are [three styles](https://api.drupal.org/api/drupal/includes%21bootstrap.inc/function/format_string/7) of placeholders:

1. `@variable`: escaped to HTML using [`check_plain()`](https://api.drupal.org/api/drupal/includes%21bootstrap.inc/function/check_plain/7).

   Use this as the default choice for anything displayed on a page on the site.

   ```php
   $title = t("@name's blog", array('@name' => $account->name));
   ```
2. `!variable`: inserted as is, with no sanitization or formatting.

   Only use this for text that has already been prepared for HTML display.
   This is useful for inserting variables into things like e-mail.

   ```php
   $message = t("You can change your settings at !url.", array(
      '!url' => l(t('My account'), "user/" . $account->uid)),
   );
```
3. `%variable`: escaped to HTML and formatted using [`drupal_placeholder()`](https://api.drupal.org/api/drupal/includes%21bootstrap.inc/function/drupal_placeholder/7), which makes it display as `<em>emphasized</em>` text.

   ```php
   t('%name-from sent %name-to an e-mail.', array(
      '%name-from' => $user->name,
      '%name-to'   => $account->name,
   ));
   ```

## JavaScript

Drupal Documentation: [Translating strings in JavaScript](https://www.drupal.org/node/323109).
All strings in JavaSctipt that will be displayed to user **must** be wrapped into [`Drupal.t()`](/drupal/drupal/blob/7.x/misc/drupal.js#L190) function:
```js
var comments = Drupal.t("Comments");
```
> Please use double quotes in JavaScript strings. Always.  
> JSHint [recommends](http://www.jshint.com/docs/options/#quotmark) using double quotes for code consistency. Otherwise it will nag during `ds grunt` task.

### Usage Examples

PR [#2928](/DoSomething/dosomething/pull/2928) replaces all hardcoded strings in Pareneue theme JavaScripts with [`Drupal.t()`](/drupal/drupal/blob/7.x/misc/drupal.js#L190) wrapper.

1. [Hardcoded string](/DoSomething/dosomething/pull/2928/files#diff-174f96f7bae8997ce390b7db7a7d1c64L33)

   ```diff
   - $uploadBtn.text("Change Pic");
   + $uploadBtn.text(Drupal.t("Change Pic"));
   ```
2. [Hardcoded string with variables](/DoSomething/dosomething/pull/2928/files#diff-1b7d8ccb653c4024ca6593572af9ffbbL37)

   ```diff
   - message: "Hey, " + string + "!"
   + message: Drupal.t("Hey, @name!", {"@name": string})
   ```
In JavaScripts [placeholders](/drupal/drupal/blob/7.x/misc/drupal.js#L160-L163) works the same as in PHP. Reference: drupal.js:168

3. [Underscore Templates](https://github.com/DoSomething/dosomething/pull/2928/files#diff-63c38b6e606583eb027859452cb9b47aL4)

   ```diff
   - <div class="__flag -staff-pick">Staff Pick</div>
   + <div class="__flag -staff-pick"><%= Drupal.t("Staff Pick") %></div>
   ```

## FAQ
### I added a string with `t()`, but can't see it
Strings are added to the [Drupal translation interface](http://dev.dosomething.org:8888/admin/config/regional/translate/translate) automatically on first `t('Your string')` called.  
Wherein Drupal must be set to the language **other than English**!

> [Adding/switching Drupal language using drush](/DoSomething/dosomething/pull/2852)

For JavaScript's `Drupal.t()` you may also need to clean JavaScript cache and reload the page once more:
- `drush cc css-js`
