The Minimalistic Event Manager includes a widget, named "Event List (MEM)". This widget allows you to display a list of events, in a way that is similar to the "Recent Posts" widget that is included in WordPress by default.

## Widget Options

The widget allows you to change the following options:

**Title:** The widget title (which is optional).

**Numbers of posts to display:** as it says. The default number is 5. This number is not directly parsed by WP_Query, hence "-1" as a shortcut for "all posts" won't work. 

**Age of posts (in days)**: allows to set a "visibility limit" for past events. Default is 7. The lowest working number is 1, a value of 0 doesn't work.

**Display past events?**: currently not used. Use **Age of posts** instead.

**Display event date?**: determines if the event date should be displayed in front of the post title, or not.

**Post types to display**: this is directly passed to WP_Query. The default value is "post", but you could enter for instance: "page", or "post, page".

## Date format of the widget

The UI doesn't allow to change the date format that is displayed. You may ask why the widget doesn't use the user-defined date format (defined in the WordPress dashboard under Settings > General), as the Recent Posts widget does. 

The reason is simple: this plugin needs to support events with a start and end date. Using the default date format would produce something like "January 11th 2016 – January 12th 2016", which is obviously sub-optimal and should be rather displayed as January 11-12 2016.

This is exactly what the built-in function [mem_date_processing()](https://github.com/ms-studio/minimalistic-event-manager/wiki/Helper-functions#mem_date_processing) does. The widget uses one of the rendered formats, "date-num" (numeric representation), which would render the above example as 11-12.01.2016 - hopefully a useful default.

### Customizing the widget date format

You can define your own custom date format, using a filter, like this:

```php
function my_custom_filter_example( $mem_date, $mem_event_list ) {
    
    // we want to create our own date, something like 12. March 2016
    // as timestamp, we use $mem_event_list["start-unix"]
    
    return date_i18n('j. F Y', $mem_event_list["start-unix"]);
    
}
add_filter( 'mem_event_date_display', 'my_custom_filter_example', 10, 2 );
```

You can place this code snippet into your theme's `functions.php` file, or into a custom plugin. The part that you want to customize is 'j. F Y' - in this example, it will produce a date formated as "12. March 2016".