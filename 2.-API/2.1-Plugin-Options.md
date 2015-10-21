WordPress has a built in set of functions for handling options (get_option, update_option, etc.) and they work well.  However once you get beyond a certain point, the number of options in a plugin can become unwieldly with the format that WordPress gives you.

Instead, I (like many other plugin authors) use a single option for my plugins which stores an array.  Managing this array can be cumbersome and so the ToolStack WP Utilities implements several functions to simplify the process:

- load_options()
- get_option( $option, $default )
- update_option( $option, $value ) 
- store_option( $option, $value ) 
- save_options()
- isset_option()

The first three mimic the built in WordPress functions and are drop in replacements, so you can simply add $TSU-> to the front of the WordPress functions and everything will work as expected.

The difference is that instead of saving the option as a unqiue option in the WordPress options table, the option will be stored as the key name or an array stored as the plugin slug.

For example, if you use the WordPress function like this:

	update_option( 'my_plugin_setting_one', true );
	update_option( 'my_plugin_setting_two', false );
	
You would have a two rows in the wp_options table one with the option name being 'my_plugin_setting_one' and the second with the option name bieng 'my_plugin_setting_two'.

Using the library instead:

	$TSU->update_option( 'setting_one', true );
	$TSU->update_option( 'setting_two', false );

You will have a single row in the WordPress options table with the option name being 'my_plugin_slug' (from when you created the $TSU object), the option value will be an array with two items, setting_one and setting_two.

The last three functions provide additional functionality:

- store_option(): update_option() will immediately write out the new array to the database, however if your updating a lot of settings sequentially you may not want to do this so store_option() will update the value in memory but not write it to the database.
- save_options(): Used in conjunction with store_option(), once you are ready, save_options() will write out the plugin options to the database.
- isset_option(): Direct access to the options array is not a good idea so there needs to be a way to tell if an option has been set.  This function will return work just like isset() but for the assoiated option name.

