The Campaign Collection (machine name `campaign_group`) is a content type which contains multiple Campaign nodes, referred to as "children" or "child Campaigns" in this documentation.  These Campaign nodes are stored in the `field_campaigns` EntityReference field.

Campaign Collections can collect Signups like a standard Campaign, and may also collect Pre-Signups, in order to broadcast communicatications to interested members.

## Pre-Launch

A Campaign Collection is considered to be in a Pre-Launch state if there are no published Campaign nodes defined in the `field_campaigns` field.  In this state:

* The Signup Form will write Pre-Signups records into the `dosomething_signup_presignup' table.
* The Prelaunch Title and Copy fields will be displayed in the Campaign Group template.

## Launch

A Campaign Collection is considered to have launched if at least one published Campaign exists in the `field_campaigns` field.