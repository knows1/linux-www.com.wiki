# ** Many are focused on Layout Builder replacing Panels, Panelizer, Display Suite, and even Paragraphs**.

***

# How can I import the configuration on a different site? [---->](https://drupal.stackexchange.com/questions/150481/how-can-i-import-the-configuration-on-a-different-site/217126)

You can get the UUID with:

`drush config-get "system.site" uuid`

### And you can change it with

drush config-set "system.site" uuid "`fjfj34-e3bb-2ab8-4d21-9100-b5etgetgd99d5`"


***

***
# There have been more than 5 failed login attempts for this account. It is temporarily blocked. Try again later or request a new password.[#](https://www.drupal.org/node/329274)

`drush sqlq "DELETE FROM flood"`