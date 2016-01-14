As part of the edit theme admin screen, there's a box called "details".  This is a custom-designed manager that I've built that allows the plugin as well as add-on plugins to add quick-and-easy metadata.  It's actually very similar in concept to the WordPress theme customizer.

The manager is made up of sections, controls, and settings.  Each section is visually indicated by tabs.  Within the sections are controls that are specific to that section.  Each section is tied to a setting (for saving).

This tutorial will walk you through some of the basics of building custom sections, controls, and settings for any add-on plugins you might want to build.

## Hooking into the manager

There's a single action hook for the manager so that there's no confusion about when to hook in.  This action hook is named `thds_theme_details_manager_register`.  This is where you register your sections, controls, and settings.

So, let's add a custom action that we'll use later:

        add_action( 'thds_theme_details_manager_register', 'jt_theme_details_register' );

        function jt_theme_details_register( $manager ) {
        }

All code dealing with the manager will go inside this callback function.

Note that a single parameter of `$manager` is passed in.  You'll need this.  It's the `THDS_Fields_Manager` object and allows you to access any public properties or methods.  Basically, it allows you to add sections, controls, and settings.  It also allows you to get or manipulate other sections, controls, and settings that are not a part of your plugin.

## Registering a section

To add a section, you'll use the `register_section()` method.  The following code will register an "Extras" section.

	$manager->register_section( 'jt_extras',
		array(
			'label' => esc_html__( 'Extras', 'jt-textdomain' ),
			'icon'  => 'dashicons-admin-generic'
		)
	);

Note that the first parameter is the unique ID/name of the section, which is `jt_extras`.  The second parameter is an array of arguments:

* `label`: The internationalized text label for the section.
* `icon`: The [WordPress Dashicon](https://developer.wordpress.org/resource/dashicons/#arrow-down-alt2) that you'd like to use to represent the section.

## Registering a control

Controls output various form fields for users to enter data. To register a custom control, use the `register_control()` method.  The following code will register an example text input field.

        $manager->register_control( 'jt_example',
        	array(
        		'section'     => 'jt_extras',
                        'type'        => 'text',
        		'attr'        => array( 'placeholder' => 'example placeholder' ),
        		'label'       => esc_html__( 'Example', 'jt-textdomain' ),
        		'description' => esc_html__( 'This is an example text input.', 'jt-textdomain' )
                )
	);

The first parameter is the unique ID/name for the control.  The second parameter is an array of arguments:

* `section`: Name of the section the control should be used for.
* `type`: The type of control to be output (see "Types" below).
* `attr`: Custom attributes for the form field (e.g., `placeholder`, `min`, `max`).
* `label`: The internationalized text label for the control.
* `description`: A short description (if needed) to further explain the control.

### Types

There are several types of fields (`type` argument) that you can use for your controls:

* `text` (default)
* `textarea`
* `checkbox`
* `select`
* `radio`

These should be fairly self-explanatory.  For the `select` and `radio` types, you'll need to add an additional argument named `choices`.  This should be an array in the form of option (array key) => label (array value) like so:

        'choices' => array(
                'apple'      => __( 'Apple',      'jt-textdomain' ),
                'orange'     => __( 'Orange',     'jt-textdomain' ),
                'watermelon' => __( 'Watermelon', 'jt-textdomain' )
        )

## Registering a setting

Settings represent post metadata that's stored on a per-post basis.  Basically, these store the result of your controls.  To register a custom setting, use the `register_setting()` method.  

The following code registers the `jt_example` setting for the `jt_example` control (note that the control and setting name should match).

        $manager->register_setting( 'jt_example',
                array(
                        'sanitize_callback' => 'sanitize_text_field'
                )
        );

The first parameter is the setting ID/name and the second parameter is an array of arguments.  In particular, the argument you need is the `sanitize_callback` argument.  You'll want to sanitize/validate based on the type of data the field is supposed to have (e.g., make sure a URL is actually a URL, an integer is an integer, etc.).

**Note #1:** One point of note is that the sanitize callback will be passed two parameters:  1) the posted setting value and 2) the setting object.

        function jt_custom_setting_callback( $value, $setting ) {}

So, if you needed to, you could write a custom sanitize callback function that could do things based on the setting object (`$setting`) or manager object (`$setting->manager`).

**Note #2:** The name of your setting will also be the name of the custom field (post meta key).

## Using settings on the front end

Now that you've added custom stuff to the details manager, you can use this data on the front end or wherever else you need it.  Because settings are just custom fields, you need only use the standard `get_post_meta()` function to get the data like the following code.

        $example = get_post_meta( thds_get_theme_id(), 'jt_example', true );

The plugin also has a meta function for getting single meta values (doesn't work with multiple values) called `thds_get_theme_meta()` if you want to use it.  You just need to pass in the theme (post) ID and meta key like so:

        $example = thds_get_theme_meta( thds_get_theme_id(), 'jt_example' );
