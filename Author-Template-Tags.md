# Author-related template tags

Authors are just regular WordPress users just like post authors.  Therefore, any user/author functions in core WP will also work for theme authors in addition to the functions listed below.

## thds_is_author()

Conditional tag to check if viewing a theme author page.  This is a wrapper function for the WordPress `is_author()`, except that it only returns `true` when viewing a theme author page.

        thds_is_author( $author = '' );

## thds_single_author_title()

Prints the single author page title.

        thds_single_author_title();

## thds_get_single_author_title()

Returns the single author page title.

        thds_get_single_author_title();

## thds_get_author_url();

Returns a theme author page URL.

        thds_get_author_url( $user_id = 0 );
