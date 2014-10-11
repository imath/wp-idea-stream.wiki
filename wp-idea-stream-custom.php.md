If you want to extend/customize some functionalities of the plugin, then i advise you to use the `wp-idea-stream-custom.php` file. Using it you will be sure WP Idea Stream will load your custom functions and if you deactivate the plugin, then it won't break anything as this file will no more be loaded.

That's the great advantage of it against putting functions into the functions.php file of your theme.

This technique reminds you something? Actually it's the same one as the BuddyPress way of adding custom functions using the [bp-custom.php](https://codex.buddypress.org/themes/bp-custom-php/) file ;)

To let WP Idea Stream load your `wp-idea-stream-custom.php`, you simply need to place it at the root of the WordPress plugins directory `/wp-content/plugins/`

![plugins/wp-idea-stream-custom.php](https://farm4.staticflickr.com/3890/15211227867_d28c2592f9_o.png)

From this specific file, i think you'll have few limits in transforming WP Idea Stream to what you always dreamed of! There are more than 230 filters and 70 actions you can hook to from this file.

Here's an example of a [wp-idea-stream-custom.php](https://gist.github.com/imath/2e91ac77f6638dcd3cc8) file containing some custom functions. I think you'll be interested by how you can add [custom fields](https://gist.github.com/imath/2e91ac77f6638dcd3cc8#file-wp-idea-stream-custom-php-L115).