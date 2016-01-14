This plugin utilizes regular roles and capabilities just like WordPress does out of the box.  If you want to customize capabilities for roles, download my [Members plugin](http://themehybrid.com/plugins/members).

## Defaults

By default, the plugin will assign the `administrator` role the appropriate capabilities on plugin activation.  The role will receive all of the capabilities listed below.

## Theme (post type) capabilities

* `create_theme_projects` - Create new themes.
* `edit_theme_projects` - Edit existing themes.
* `edit_others_theme_projects` - Edit other users' themes.
* `publish_theme_projects` - Publish new themes.
* `read_private_theme_projects` - Read/View themes with the private post status.
* `delete_theme_projects` - Delete your themes in general.
* `delete_private_theme_projects` - Delete themes with the private post status.
* `delete_published_theme_projects` - Delete themes that have been published.
* `delete_others_theme_projects` - Delete other users' themes.
* `edit_private_theme_projects` - Edit themes with the private post status.
* `edit_published_theme_projects` - Edit themes after they've been published.

## Subject (taxonomy) capabilities

* `manage_theme_subjects` - Create, edit, or delete subjects.
* `edit_theme_projects` - Assign subjects to a theme.

## Feature (taxonomy) capabilities.

* `manage_theme_features` - Create, edit, or delete features.
* `edit_theme_projects` - Assign subjects to a theme.
