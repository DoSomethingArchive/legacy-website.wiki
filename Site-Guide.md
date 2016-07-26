How to use this thing!

## Uploading files

_Access: creative team_

To upload a file directly to the site, go to `admin/content/files` and upload the file.

**IMPORTANT** After upload, select the file from the table list, and click on the "Update" button to "Indicate that the selected files are permanent and should not be deleted".

![Files](https://s3.amazonaws.com/uploads.hipchat.com/34218/298747/ZbldzlPf6UsIVXU/permanent.png)

## Editing Quantity on Reportbacks

As a site admin, you can edit the quantity on a reportback. 

1. Go to the backend, and look at the reportbacks (RB), for example https://www.dosomething.org/node/2805/rb
2. Click on the RB item # above the image to get to the alpha permalink view
![](https://dosomething.slack.com/files/jen/F1UUHU0AF/screen_shot_2016-07-25_at_5.31.03_pm.png)
3. Click “edit” at the top of the alpha permalink view 
https://dosomething.slack.com/files/jen/F1V0QG8MV/screen_shot_2016-07-25_at_5.31.09_pm.png
4. Scroll down to update quantity!
https://dosomething.slack.com/files/jen/F1V0JGCDN/screen_shot_2016-07-25_at_5.32.57_pm.png

## Redirects

_Access: site admin_

e.g. http://www.dosomething.org/jeans redirects to http://www.dosomething.org/campaign/teens-jeans

Add, edit, and delete redirects here: https://www.dosomething.org/admin/config/search/redirect

1. Click Add Redirect
2. In the From field, put the vanity URL that you'd like. e.g. `jeans`
3. In the To field, put the URL that you'd like to direct that to. Ideally as a node ID, in the format `node/666`, you could also enter this as `campaigns/teens-jeans`

## Member Count tokens

The Member Count tokens can be used anywhere Drupal tokens are supported, such as within a Metatag description.

**[site:member-count]** Displays current member count formatted as "3,167,131".
**[site:member-count-readable]** Displays current member count formatted as "3.1 million".

![Tokens](https://s3.amazonaws.com/uploads.hipchat.com/34218/298747/knIhLhwcPBpApyR/Screen%20Shot%202014-12-01%20at%205.29.20%20PM.png)