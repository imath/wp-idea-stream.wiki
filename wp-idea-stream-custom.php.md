# The global custom file
If you want to extend/customize some functionalities of the plugin, then i advise you to use the `wp-idea-stream-custom.php` file. Using it you will be sure WP Idea Stream will load your custom functions and if you deactivate the plugin, then it won't break anything as this file will no more be loaded.

That's the great advantage of it against putting functions into the functions.php file of your theme.

This technique reminds you something? Actually it's the same one as the BuddyPress way of adding custom functions using the [bp-custom.php](https://codex.buddypress.org/themes/bp-custom-php/) file ;)

To let WP Idea Stream load your `wp-idea-stream-custom.php`, you simply need to place it at the root of the WordPress plugins directory `/wp-content/plugins/`

![plugins/wp-idea-stream-custom.php](https://farm4.staticflickr.com/3890/15211227867_d28c2592f9_o.png)

From this specific file, i think you'll have few limits in transforming WP Idea Stream to what you always dreamed of! There are more than 230 filters and 70 actions you can hook to from this file.

Here's an example of a [wp-idea-stream-custom.php](https://gist.github.com/imath/2e91ac77f6638dcd3cc8) file containing some custom functions. I think you'll be interested by how you can add [custom fields](https://gist.github.com/imath/2e91ac77f6638dcd3cc8#file-wp-idea-stream-custom-php-L115).

# On Multisite configs, a custom file for each blog!
When using WP Idea Stream on a multisite config, it can be interesting to include some custom features that can be different for each or some blogs. Since version 2.2.0 of the plugin, it's of course always possible to add a global ```wp-idea-stream-custom.php``` file that will be loaded for each blog, but it's also possible to add a custom file for the current blog by creating a file named: ```wp-idea-stream-custom-[blog_id].php``` where you can replace [blog_id] with the blog id of the blog you wish to include very specific features to.

![Custom file for blog 2](https://farm1.staticflickr.com/768/20758993768_b90bbc4860_o.png)

For example: as shown on the above image, you can add a ```wp-idea-stream-custom-2.php``` file which will only be loaded when the current blog of the network being browsed is the one having the ID == 2.