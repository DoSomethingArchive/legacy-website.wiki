#### Overview
We support multilingual content with help of [`Entity Translation`](https://www.drupal.org/project/entity_translation) module in combination with [`Title`](https://www.drupal.org/project/title) module.

#### Entity Translation
The Entity Translation module allows entities (such as nodes) to be translated into different languages. Entity Translation provides field-level translation, so that site builders can select which fields should be translatable. It provides a UI for users to translate these fields into other languages. Entity Translation is now in Drupal 8 core<sup>[1](https://www.drupal.org/node/1280632)</sup>.

We decide to use Entity Translation because content translations share the same DB identificator (id) as the original content. For example [Clean and Green](https://www.dosomething.org/us/campaigns/clean-and-green) campaign is always `3413`, doesn't matter if it's in [Portuguese](https://www.dosomething.org/br/voluntario/limpo-e-sustent%C3%A1vel) or [Spanish](https://www.dosomething.org/mx/voluntario/limpio-y-ecol%C3%B3gico).

This is achieved through utilizing Drupal [Field Language API](https://api.drupal.org/api/drupal/modules%21field%21field.multilingual.inc/group/field_language/7) native support. All fields use the following structure:

```
$entity->{$field_name}[$langcode][$delta][$column_name]
```

##### Enabling Taxnomony
Taxonomy Terms translation is already enabled for all vocabularies.