`theme_subject` is a taxonomy.  Therefore, any WordPress taxonomy template tags will work in addition to the ones listed below.

## thds_is_subject()

Conditional tag to check if viewing a subject archive page.  This is a wrapper function for `is_tax()`.

        thds_is_subject( $term = '' );