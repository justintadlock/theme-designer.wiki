`theme_feature` is a taxonomy.  Therefore, any WordPress taxonomy template tags will work in addition to the ones listed below.

## thds_is_feature()

Conditional tag to check if viewing a feature archive page.  This is a wrapper function for `is_tax()`.

        thds_is_feature( $term = '' );