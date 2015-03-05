Let's start with a simple example.

## Example 1: a fixed time range ##

We want to look for dates from a fixed time range, such as: 

* All the posts with a **start date** ranging from January to March 2012.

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
  'orderby'  => 'meta_value',
  'order'  => 'DESC', // DESC = newest first, ASC = oldest first
);
$query = new WP_Query( $args );

?>
```

It's important to note that the (default) field type of the comparison string is CHAR, not NUMERIC. So the sorting is strictly alphabetic. And that’s exactly what we want, since our date strings - with hyphens and colons - aren’t strictly numeric.

You may wonder why we defined the **end value** as '2012-03-32'. If we defined it as '2012-03-31', our filter would not retain a date string like "2012-03-31 20:00". Therefore, putting '32' as the day is a shortcut for including anything fits into the '2012-03' range. We could also write '2012-03-31 23:59', or '2012-03-99' – both will work fine, the output will be the same.

## Example 2: a relative time range (relative to post) ##

Our second example: 

* We want to display the event that is _following the current post_. 

The result will be quite similar to the "previous/next" posts of a classic blog navigation, but taking in consideration the **event date** rather than the publishing date.

We will proceed in two steps. First, we have to check if the current post has an event date, and retrieve it. For that, we use the code explained on the [[how to display the dates]] page:

```php
<?php
$orig_start_date = get_post_meta($post->ID, '_mem_start_date', true);
?>
```

The second step: once we have our string (the start date), we create a new query that will search for the next event, using the "greather than" comparison:

```php
<?php
// test if we have a date
if ($orig_start_date !== "" ) {
	
// the next event
    
$meta_query = new WP_Query( array(
  'meta_key' => '_mem_start_date',
  'meta_value' => $orig_start_date,
  'meta_compare' => '>',
  'posts_per_page' => 1,
));
  
if ( $meta_query->have_posts() ) : ?>
  <div>
  <h1>&rarr; Next event:</h1>
  <?php
  while( $meta_query->have_posts() ) : $meta_query->the_post(); ?>
			  
    <h2><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></h2>
    <?php
	include( TEMPLATEPATH . '/inc/event-date.php' );
	  if ($event_date != '') {
	    echo '<div class="event-date-box">';
	    echo $event_date;
	    echo "</div>";
          }
			
  endwhile; 
  echo '</div>';
 wp_reset_postdata();
endif; 
?>
```

Notes: 

* This example includes some markup, you should replace it with your own.
* The renderding of the event date is carried out in another file, '/inc/event-date.php'. Handle this as you like, but we think it’s good practice to use an include for that. See [[How to display the dates]] for details.

## Example 3: another relative time range (relative to the _now_) ##

A third example: we want to display events that are occurring in a time range that isn't relative to some post, but relative to the _real_ time, the time of _today_ (from a more technical perspective, it will be the _server time_).

```php
<?php 		//The Query

				// Date range: 
				// we could define + / - 3 months...
				
				global $nfo_unix_now; // = YYYY-mm-dd
				
				
				$nfo_date_expiration =   ( 2 * DAY_IN_SECONDS ); // 2 jours
				
				$nfo_unix_limit = ( $nfo_unix_now - $nfo_date_expiration );

				$nfo_age_limit = date_i18n( "Y-m-d", $nfo_unix_limit);

				global $wp_query;
				$args = array_merge( $wp_query->query, array( 
						'posts_per_page' => 5,
						'meta_key' => '_mem_start_date',
						'meta_value'	=> $nfo_age_limit,
						'meta_compare'	=> '>=',
						'orderby'  => 'meta_value',
						'order'  => 'DESC',
				
				 ) );
				
				// query_posts('category_name=news,interviews&posts_per_page=5');
				
				query_posts( $args );
				
				$exclude_id = array();
				// create an array to prevent stuff from appearing two times
				
				// cat 6 = news, 27 = interviews
				if (have_posts()) : 
				
				?>
				<h1>Current Events</h1>
<?php 

				while (have_posts()) : the_post(); ?>

					<h2 <?php post_class() ?> >
					
					<a href="<?php the_permalink() ?>" rel="bookmark"><?php the_title(); ?></a></h2>

					<div class="format_text">
					<?php the_excerpt(); ?>
					</div><!--.format_text-->
					
					<?php
					
					// add ID into array
					$exclude_id[] = get_the_ID();
					
					 ?>
					
<?php endwhile; ?>
```

## References 

About the Custom Field query paramaters:

* http://codex.wordpress.org/Class_Reference/WP_Query#Custom_Field_Parameters
* http://scribu.net/wordpress/advanced-metadata-queries.html