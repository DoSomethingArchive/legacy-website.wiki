## Features

### Content Types

Each content type should be defined in a separate feature module, with naming convention dosomething_[content_type_machine_name].  The feature should also contain:

* user permissions of which roles can create, edit, and delete the content type.
* meta tag settings
* pathauto pattern variable

All changes made to the content type, e.g. adding, modifying, deleting fields, should have the corresponding changes updated in the feature module.


### Views

All views should be defined in a feature.  If the view is specific to a content type, it should live in the dosomething_content_type feature.