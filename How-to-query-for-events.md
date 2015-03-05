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

Since version 1.0.5 of the plugin, it includes the function `mem_date_of_today()`, that will return an array, containing different representations of the current time.

```php
<?php

// We define the current date, using the included function.
$mem_today = mem_date_of_today();

// We set a limit for past events:              
$mem_date_expiration = ( 2 * DAY_IN_SECONDS ); 
// Here we will display them up to 2 days after they occurred. 
// Change that number according to your requirements.

$mem_unix_limit = ( $mem_today["unix"] - $mem_date_expiration );
$mem_age_limit = date_i18n( "Y-m-d", $mem_unix_limit);

// Now, the custom query:
$args = array( 
  'posts_per_page' => 5,
  'meta_key' => '_mem_start_date',
  'meta_value'  => $mem_age_limit,
  'meta_compare'    => '>=',
  'orderby'  => 'meta_value',
  'order'  => 'DESC',
  'ignore_sticky_posts' => true
);

$the_query = new WP_Query( $args );

if ( $the_query->have_posts() ) :
?>
 <h1>Current Events</h1>
<?php 

  while ( $the_query->have_posts() ) : $the_query->the_post(); ?>

  <h2 <?php post_class() ?> >
  <a href="<?php the_permalink() ?>"><?php the_title(); ?></a>
  </h2>
  
  <?php 
  
  // Display the date, using the ready-made function.
  
  $mem_event_date =  mem_date_processing( 
  	get_post_meta(get_the_ID(), '_mem_start_date', true) , 
  	get_post_meta(get_the_ID(), '_mem_end_date', true)
  );
  
   ?>
  <span class="post-date">
  Date: <?php echo $mem_event_date["date-num"]; ?>
   </span>

  <div class="post-excerpt">
  <?php the_excerpt(); ?>
  </div>

  <?php endwhile; ?>
  <?php wp_reset_postdata(); ?>
<?php else : ?>
  <p><?php _e( 'No upcoming events.' ); ?></p>  
<?php endif; ?>
```

**Note:** In this example, we are only testing the *start date*. Depending of your use case, you may want to test both *start date* and *end date*.

## References 

About the Custom Field query paramaters:

* http://codex.wordpress.org/Class_Reference/WP_Query#Custom_Field_Parameters
* http://scribu.net/wordpress/advanced-metadata-queries.html