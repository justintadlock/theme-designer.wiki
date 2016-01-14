The plugin will integrate with the WordPress.org API to store information about themes that you have hosted there.

## Enabling WordPress.org Integration

To enable integration with the API, simply go to Themes > Settings in the admin and find the "Integration" section.  Tick the checkbox next to "Use the WordPress.org themes API?".

To avoid bombarding WordPress.org's server, theme information is stored for a set number of days.  By default, this is set to 3 days.  However, you can go as low as 1 day or change it to a higher number of days.

## Per-theme integration

In order for the integration to take effect, you also have to set your WordPress.org theme slug on a per-theme basis.  This means that you can have some themes integrated and some not (it's up to you).

When editing or creating a theme, click on the "Integration" tab in the "Details" meta box.  You'll be able to enter your WordPress.org theme slug.  For example, the slug for my own [Stargazer](https://wordpress.og/themes/stargazer) theme is `stargazer`.  So, I'd just enter that slug.  Once the post is saved, integration will work for that particular theme.

## Overwriting data

If a theme integrates with WordPress.org, you may not want to enter some fields in the theme details box.  It's really up to you.  If no values are present for the following, the WordPress.org integration will take over.

* Version
* Download URL
* Demo URL
* Repository URL
* Support URL
* Translation URL

*Example: You may have a custom support URL and not want to point to the WordPress.org forums.  If that's the case, enter your custom URL.  Else, leave it empty.  The support URL will be point to WordPress.org.*

## Downloads and ratings

The theme has built-in features for storing/retrieving downloads and ratings.  However, I thought it best to leave the handling of this to add-on plugins or API integrations.

Therefore, the WordPress.org feature will pull downloads and ratings from the API.  Otherwise, this feature is not exposed by default.