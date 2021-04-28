On some sites (and in some situations), you may want to change the default labels for beds (e.g. studio), baths (e.g. simply not displaying 0 baths), or square footage (sqft vs sqrft).

Luckily, there are hooks in place to do just that. Each of the default filters takes the numerical value, and adds text to it. So, when you change that, you'll want to remove the default filter before proceeding.

Example for square feet:

```
remove_filter( 'apartmentsync_customize_sqft_text', 'apartmentsync_default_beds_text', 10, 1  );
add_filter( 'apartmentsync_customize_sqft_text', 'override_sqft_text', 20, 1  );
function override_sqft_text( $sqft_range ) {	
    
    // bail if there isn't a value
    if ( $sqft_range == null )
        return;

    return $sqft_range . ' square feet';

}
```

Filters for beds and baths:

```
remove_filter( 'apartmentsync_customize_baths_text', 'apartmentsync_floorplansgrid_customize_baths_text', 10, 1 );
remove_filter( 'apartmentsync_customize_beds_text', 'apartmentsync_floorplansgrid_customize_beds_text', 10, 1 );
```