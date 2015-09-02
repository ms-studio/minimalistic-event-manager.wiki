This article will teach you a couple of useful WordPress and php functions that will help you to fully use the plugin.

## Testing for the custom fields

The first thing we need to do, is to check for the presence of our **custom fields**. For that, we need to remember how our custom fields are named:

* `_mem_start_date` contains the **start date**.
* `_mem_end_date` contains the **end date**.
* `_mem_repeat_date` contains the **repeat dates**.

Those names are hardcoded into the plugin, so they won't ever change (unless you edit the plugin files). They begin with an underscore, so they won't show up in your ordinary custom fields dropdown menu.

A few things to remember: 

- The **start date** is mandatory: the **end date** or **repeat date** cannot be saved if there is no **start date**.
- We can have only one **start date** and one **end date**, but we can have an unlimited number of **repeat dates**.

This is how we can test for the **start** and **end date** custom fields:

```php
<?php
$mem_start_date = get_post_meta($post->ID, '_mem_start_date', true);
$mem_end_date = get_post_meta($post->ID, '_mem_end_date', true);
?>
```

## Displaying the start and end dates

Until now, our code doesn't output anything yet. A first step for making our fields visible would be something like this:

```php
<?php
if ($mem_start_date !== "" ) {
  echo '<p>start date: '.$mem_start_date.'</p>';
}
if ($mem_end_date !== "" ) {
  echo '<p>end date: '.$mem_end_date.'</p>';
}
?>
```

Assuming that you are adding the dates to posts, you would place this code in your `single.php` file (of course this depends of your theme's architecture).

Once you get this working, you can start to tweak the formatting of the dates.

## Testing for repeat dates

It's very similar to the previous case, but we have to work with an **array**, since that field can hold several date entries :

```php
<?php
$mem_repeats = get_post_meta($post->ID, '_mem_repeat_date', false);
?>
```

## Displaying the repeat dates

In order to display the result, we will loop through our array. In order to make the output more readable, the code below adds the words "on", "and", and commas as separators. We also use the `sort()` function, wich puts the content of the array into chronological order. 

```php
<?php
if ($mem_repeats) {
  ?><div class="date-repeats">
  This event repeats <?php
	
  $nr_of_repeats = count($mem_repeats);
  $repeat_counter = 1;
  sort($mem_repeats);
	
  foreach($mem_repeats as $date_repeat) {
				
    if ($nr_of_repeats == 1) {
      echo 'on ';
    } else if ($nr_of_repeats > 1) {
				
      if ($repeat_counter == 1) {
        // the first item
        echo 'on ';
      } else if ($repeat_counter == $nr_of_repeats ) {
        // the last item
        echo ' and ';
      } else {
        echo ', ';
      }
    }
				
    echo $date_repeat;

    $repeat_counter++; // increment by one
    }     	
  ?>.</div><?php
}
?>
```
If we apply the sample code above, here is how the result looks like:

![title](http://ms-studio.net/files/mem/display-date-fields.png)

As you see, we haven't been formatting the dates so far, so we see the raw output of our custom fields. Now, lets move towards the next step...

## Formatting the dates

With version 1.0.5 of the plugin, you can use an included function - `mem_date_processing()` - that provides some common ways of formatting your dates. 

Here is a code example that could be used in your `single.php` template:

```php

// First, check if date fields are present.
// This will return an array with formatted dates.
$mem_date = mem_date_processing( 
    get_post_meta($post->ID, '_mem_start_date', true) , 
    get_post_meta($post->ID, '_mem_end_date', true)
);

// Second step: display the date
if ($mem_date["start-iso"] !=="") { // show the event date
    echo '<div class="event-date">';
    echo $mem_date["date"];
    echo '</div>';
} else { // no event date? - show the publication date
    ?>
    <div class="pub-date">Posted on <?php the_time('j F'); ?></div>
    <?php
}
```

For a deeper look at the `mem_date_processing()` helper function, read [the full documentation](https://github.com/ms-studio/minimalistic-event-manager/wiki/Helper-functions#mem_date_processing).

If those "presets" doesn't meet your needs in term of formatting, you can create your own date display using the PHP date function. Help yourself with this documentation:

http://php.net/manual/en/function.date.php

Or if you want your dates localized, use this one:

http://codex.wordpress.org/Function_Reference/date_i18n

### Example: display the time only

Let's imagine that you want to display *only the time*, such as: `9:30 PM`.

The `mem_date_processing()` doesn't offer that as a preset, so let's build it with the `date()` function. 

In the code example above, you would change this line:

```php
echo $mem_date["date"];
```

into this:

```php
echo date( 'g:i A', $mem_date["start-unix"] );
```

Caveats: 

- The line above shows only the time of the start date, not the end date.
- The example above doesn't test if the time information has been entered.

A simple way to check if time information has been entered, is to test for the string length of the "ISO" date representation:

```php
if ( strlen($mem_date["start-iso"]) > 10 ) {
 echo date( 'g:i A', $mem_date["start-unix"] );
}
```

### Example: show only current and future events

If we want to limit the date display to future and current events, we can use a conditional:

```php
if ( $mem_date["is-future"] === true ) {
 echo $mem_date["date"];
}
```

The `mem_date_processing()` function includes two keys that you can use:

- `$mem_date["is-future"]` = returns `true` if the *start date* is in the future.
- `$mem_date["is-ongoing"]` = returns `true` if either the *start* or *end date* is in the future.

## Notes and references

The `get_post_meta` function is [documented in the Codex](http://codex.wordpress.org/Function_Reference/get_post_meta).