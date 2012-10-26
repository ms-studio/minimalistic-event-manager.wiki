This article will teach you a couple of useful WordPress and php functions that will help you to fully use the plugin.

## Testing for the custom fields

The first thing we need to do, is to check for the presence of our **custom fields**. For that, we need to remember how our custom fields are named:

* `_mem_start_date` contains the Start Date.
* `_mem_end_date` contains the End Date.
* `_mem_repeat_date` contains the Repeat Dates.

Those names are hardcoded into the plugin, so they won't ever change (unless you edit the plugin files). They begin with an underscore, so they won't show up in your ordinary custom fields dropdown menu.

A few things to remember: 
- The **start date** is **mandatory**: the **end date** or **repeat date** cannot be saved if there is no **start date**.
- We can have only one **start date** and one **end date**, but we can have an unlimited number of **repeat dates**.

So this is how we can test for the **start** and **end date** custom fields:

```php
<?php
$mem_start_date = get_post_meta($post->ID, '_mem_start_date', true);
$mem_end_date = get_post_meta($post->ID, '_mem_end_date', true);
?>
```

## Testing for repeat dates

Pretty similar, but we have to ouptut an **array**, since that field can hold several items :

```php
<?php
$mem_repeats = get_post_meta($post->ID, '_mem_repeat_date', false);
?>
```

The `get_post_meta` function is [fully documented in the Codex](http://codex.wordpress.org/Function_Reference/get_post_meta).