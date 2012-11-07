Let's start with a simple example.

We want to look for dates from a fixed time range, such as: all the posts with a **start date** ranging from January to March 2012.

Here is how that query would look like:

```php
<?php

$args = array(
  'post_type' => 'any',
  'posts_per_page' => -1,
  'meta_query' => array(
    array(
      'key' => '_mem_start_date',
      'value' => array( 2012-01, 2012-03 ),
      'compare' => 'BETWEEN'
    )
  )
);
$query = new WP_Query( $args );

?>
```

## References 

About the Custom Field query paramaters:

* http://codex.wordpress.org/Class_Reference/WP_Query#Custom_Field_Parameters
* http://scribu.net/wordpress/advanced-metadata-queries.html