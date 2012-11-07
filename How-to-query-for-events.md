Let's start with a simple example.

## Example 1: a fixed time range ##

We want to look for dates from a fixed time range, such as: 

* all the posts with a **start date** ranging from January to March 2012.

Here is how that query would look like:

```php
<?php

$args = array(
  'meta_query' => array(
    array(
      'key' => '_mem_start_date',
      'value' => array( '2012-01', '2012-03-32' ),
      'compare' => 'BETWEEN'
    )
  ),
);
$query = new WP_Query( $args );

?>
```

It's important to note that the (default) field type of the comparison string is CHAR, not NUMERIC. So the sorting is strictly alphabetic. And that’s exactly what we want, since our date strings - with hyphens and colons - aren’t strictly numeric.

Also note that we defined the end string as '2012-03-32'. If we defined it as '2012-03-31', our filter would not retain a date string like "2012-03-31 20:00". So putting '32' as the day is a shortcut for including anything fits into the '2012-03' range. We could just as well write '2012-03-31 23:59', or '2012-03-99' -- the output would be the same.

## References 

About the Custom Field query paramaters:

* http://codex.wordpress.org/Class_Reference/WP_Query#Custom_Field_Parameters
* http://scribu.net/wordpress/advanced-metadata-queries.html