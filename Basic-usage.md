This article will teach you a couple of useful WordPress and php functions that will help you to fully use the plugin.

## Testing for the Custom Fields

The first thing we need to do, is to check for the presence of our Custom Fields. For that, we need to remember how our Custom Fields are named:

* `_mem_start_date` contains the Start Date.
* `_mem_end_date` contains the End Date.
* `_mem_repeat_date` contains the Repeat Dates.

Those names are hardcoded into the plugin, so they won't change (unless you edit the plugin files). They begin with an underscore, so they won't show up in your ordinary Custom Fields dropdown menu.

A few things to remember: 
- The **Start Date** is **mandatory**: the **End Date** or **Repeat Date** cannot be saved if there is no Start Date.
- We can have only one **Start Date** and one **End Date**, but we can have an unlimited number of **Repeat Dates**.

So this is how we can test for the **start** and **end date** Custom Fields:

```php
<?php
$date_repeats = get_post_meta($post->ID, '_mem_repeat_date', false);
?>
```

## Testing for repeat dates

Pretty similar, but we have to ouptut an array, since there can be several items:

```php
<?php
$date_repeats = get_post_meta($post->ID, '_mem_repeat_date', false);
?>
```

The `get_post_meta` function is [fully documented in the Codex](http://codex.wordpress.org/Function_Reference/get_post_meta).