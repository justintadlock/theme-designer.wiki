# Theme Template Tags

`theme` is a post type.  Therefore, any WordPress post template tags will work in addition to the ones listed below.

## thds_get_theme_id()

Wrapper function for `get_the_ID()`.  Returns the current theme (post) ID in the loop.

        thds_get_theme_id( $theme_id = 0 );

## thds_is_theme()

Checks if the given post is a theme post.

	thds_is_theme( $theme_id = 0 );

## thds_is_theme_sticky()

Checks if a theme is sticky.

	thds_is_theme_sticky( $theme_id = 0 );

## thds_is_single_theme()

Checks if viewing a single theme.  Wrapper function for `is_single()`.

	thds_is_single_theme( $post = '' );

## thds_is_theme_archive()

Checks if viewing the theme archive.  Wrapper function for `is_post_type_archive()`.

	thds_is_theme_archive();

## thds_is_parent_theme()

Checks if the theme is considered a parent theme.  Always `true` unless it's a child theme.  This means that `$post->post_parent` is `0`.

	thds_is_parent_theme( $theme_id = 0 );

## thds_is_child_theme()

Checks if the theme is considered a child theme.  Checks if `$post->post_parent` is greater than `0`.

	thds_is_child_theme( $theme_id = 0 );

## thds_is_theme_on_github()

Checks if the theme is hosted on GitHub.  Requires a repo URL to return `true`.

        thds_is_theme_on_github( $theme_id = 0 );

## thds_is_theme_on_bitbucket()

Checks if the theme is hosted on BitBucket.  Requires a repo URL to return `true`.

        thds_is_theme_on_bitbucket( $theme_id = 0 );

## thds_theme_archive_url()

Prints the escaped theme archive URL.

	thds_theme_archive_url();

## thds_get_theme_archive_url()

Returns the raw theme archive URL.   Wrapper function for `post_type_archive_link()`.

	thds_get_theme_archive_url();

## thds_theme_url()

Prints the escaped single theme permalink.

	thds_theme_url( $theme_id = 0 );

## thds_get_theme_url()

Returns the raw single theme permalink.  Wrapper function for `get_permalink()`.

	thds_get_theme_url( $theme_id = 0 );

## thds_theme_title()

Prints the theme title/name.

	thds_theme_title( $theme_id = 0 );

## thds_get_theme_title()

Returns the theme title/name.

	thds_get_theme_title( $theme_id = 0 );

## thds_theme_content()

Prints the theme content.  Similar to `the_content()` but without `the_content` filters.

	thds_theme_content( $theme_id = 0 );

## thds_get_theme_content()

Returns the theme content.

	thds_get_theme_content( $theme_id = 0 );

## thds_theme_excerpt()

Prints the theme excerpt/description.  Similar to `the_excerpt()` but without `the_excerpt` filters.

	thds_theme_excerpt( $theme_id = 0 );

## thds_get_theme_excerpt()

Returns the theme excerpt.

	thds_get_theme_excerpt( $theme_id = 0 );

## thds_theme_author_id()

Prints the theme author ID.

	thds_theme_author_id( $theme_id = 0 );

## thds_get_theme_author_id()

Returns the theme author ID.

	thds_get_theme_author_id( $theme_id = 0 );

## thds_theme_author()

Prints the theme author display name.

	thds_theme_author( $theme_id = 0 );

## thds_get_theme_author()

Returns the theme author display name.

	thds_get_theme_author( $theme_id = 0 );

## thds_theme_author_url()

Prints the escaped theme author URL.

	thds_theme_author_url( $theme_id = 0 );

## thds_get_theme_author_url()

Returns the raw theme author URL.

	thds_get_theme_author_url( $theme_id = 0 );

## thds_theme_author_link()

Prints the theme author link.

	thds_theme_author_link( $theme_id = 0 );

## thds_get_theme_author_link()

Returns the theme author link.

	thds_get_theme_author_link( $theme_id = 0 );

## thds_get_parent_theme_id()

Returns the parent theme ID.  Returns `0` for themes that don't have parents.  The parent theme ID is stored as `$post->post_parent`.

	thds_get_parent_theme_id( $theme_id = 0 );

## thds_get_parent_theme()

Returns the parent theme post object or `false` if there is no parent theme.

	thds_get_parent_theme( $theme_id = 0 );

## thds_theme_version()

Prints the theme version.

	thds_theme_version( $theme_id = 0 );

## thds_get_theme_version()

Returns the theme version.

	thds_get_theme_version( $theme_id = 0 );

## thds_theme_download_url()

Prints the escaped theme download URL.

	thds_theme_download_url( $theme_id = 0 );

## thds_get_theme_download_url()

Returns the raw theme download URL.

	thds_get_theme_download_url( $theme_id = 0 );

## thds_theme_demo_url()

Prints the escaped theme demo URL.

	thds_theme_demo_url( $theme_id = 0 );

## thds_get_theme_demo_url()

Returns the raw theme demo URL.

	thds_get_theme_demo_url( $theme_id = 0 );

## thds_theme_repo_url()

Prints the escaped theme repository URL.

	thds_theme_repo_url( $theme_id = 0 );

## thds_get_theme_repo_url()

Returns the raw theme repository URL.

	thds_get_theme_repo_url( $theme_id = 0 );

## thds_theme_purchase_url()

Prints the escaped theme purchase URL.

	thds_theme_purchase_url( $theme_id = 0 );

## thds_get_theme_purchase_url()

Returns the raw theme purchase URL.

	thds_get_theme_purchase_url( $theme_id = 0 );

## thds_theme_support_url()

Prints the escaped theme support URL.

	thds_theme_support_url( $theme_id = 0 );

## thds_get_theme_support_url()

Returns the raw theme support URL.

	thds_get_theme_support_url( $theme_id = 0 );

## thds_theme_translate_url()

Prints the escaped theme translation URL.

	thds_theme_translate_url( $theme_id = 0 );

## thds_get_theme_translate_url()

Returns the raw theme translation URL.

	thds_get_theme_translate_url( $theme_id = 0 );

## thds_theme_docs_url()

Prints the escaped theme documentation URL.

	thds_theme_docs_url( $theme_id = 0 );

## thds_get_theme_docs_url()

Returns the raw theme documentation URL.

	thds_get_theme_docs_url( $theme_id = 0 );

## thds_theme_wporg_slug()

Prints the theme WordPress.org slug.

	thds_theme_wporg_slug( $theme_id = 0 );

## thds_get_theme_wporg_slug()

Returns the theme WordPress.org slug.

	thds_get_theme_wporg_slug( $theme_id = 0 );

## thds_theme_download_count()

Prints the theme download count/number.

	thds_theme_download_count( $theme_id = 0 );

## thds_get_theme_download_count()

Returns the theme download count/number.

	thds_get_theme_download_count( $theme_id = 0 );

## thds_theme_rating()

Prints the theme rating (5.0 scale).

	thds_theme_rating( $theme_id = 0 );

## thds_get_theme_rating()

Returns the theme rating (5.0 scale).

	thds_get_theme_rating( $theme_id = 0 );

## thds_theme_rating_count()

Prints the number of ratings a theme has.

	thds_theme_rating_count( $theme_id = 0 );

## thds_get_theme_rating_count()

Returns the number of theme ratings.

	thds_get_theme_rating_count( $theme_id = 0 );
