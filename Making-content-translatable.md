#### Overview
We support multilingual content with help of [`Entity Translation`](https://www.drupal.org/project/entity_translation) module in combination with [`Title`](https://www.drupal.org/project/title) module.

#### Entity Translation
The Entity Translation module allows entities (such as nodes) to be translated into different languages. Entity Translation provides field-level translation, so that site builders can select which fields should be translatable. It provides a UI for users to translate these fields into other languages. Entity Translation is now in Drupal 8 core<sup>[1](https://www.drupal.org/node/1280632)</sup>.

We decide to use Entity Translation because content translations share the same DB identificator (id) as the original content. For example [Clean and Green](https://www.dosomething.org/us/campaigns/clean-and-green) campaign is always `3413`, doesn't matter if it's in [Portuguese](https://www.dosomething.org/br/voluntario/limpo-e-sustent%C3%A1vel) or [Spanish](https://www.dosomething.org/mx/voluntario/limpio-y-ecol%C3%B3gico).

This is achieved through utilizing Drupal [Field Language API](https://api.drupal.org/api/drupal/modules%21field%21field.multilingual.inc/group/field_language/7) native support. All fields use the following structure:

```
$entity->{$field_name}[$langcode][$delta][$column_name]
```

##### Enabling Nodes
Let's say, you want to enable translation for [`Is Staff Pick`](http://dev.dosomething.org:8888/admin/structure/types/manage/campaign/fields/field_staff_pick) field, attached to [Campaign](http://dev.dosomething.org:8888/admin/structure/types/manage/campaign) content type.

1. [Make sure](http://dev.dosomething.org:8888/admin/structure/types/manage/campaign) field translation is enabled for Campaigns:

  ![image](https://cloud.githubusercontent.com/assets/672669/11756288/9dd4cc64-a061-11e5-9745-a94f81d39b27.png)

2. Go to Content -> [Manage Fields](http://dev.dosomething.org:8888/admin/structure/types/manage/campaign/fields)
3. Click [Edit](http://dev.dosomething.org:8888/admin/structure/types/manage/campaign/fields/field_staff_pick) on "Is Staff Pick", scroll down to "IS STAFF PICK FIELD SETTINGS".
4. Click "Enable translation" it will take you to the following dialog

  ![image](https://cloud.githubusercontent.com/assets/672669/11756728/caedd1e8-a064-11e5-9079-07dbb5ef203b.png)

5. Uncheck "Copy translation". We'll do it later using drush.
6. Confirm
7. Find out to which feature the field is saved to:

  ```
drush fc field_base | grep field_staff_pick
 field_base:field_staff_pick                Provided by: dosomething_campaign
```
8. Update `dosomething_campaign` feature: `drush fu dosomething_campaign`
9. Branch, commit, push, create PR.
10. Copy existing translation using custom drush command:

   ```
❯ drush ds-global-field-fix field_staff_pick
Replacing field values for field_staff_pick.
Data successfully processed.
```

  You'll need to do it on production.

11. If have multiple fields to enable translations for and you want to make sure you don't forget to run `drush ds-global-field-fix` for each one, use `ds-global` here, see example in [#5892](https://github.com/DoSomething/phoenix/pull/5892/files). You still are going to need to run `ds-global` on production.

##### Enabling Taxonomony
Taxonomy Terms translation is already enabled for all vocabularies. You only can enable translation per specific fields attached to a vocabulary.