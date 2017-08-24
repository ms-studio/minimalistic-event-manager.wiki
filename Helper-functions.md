The plugin provides two helper functions, that you can use when the plugin is activated:

## mem_date_of_today()

This function - [see the code here](https://github.com/ms-studio/minimalistic-event-manager/blob/master/functions/date-function.php#L12) - returns an array with current date information.

### Keys returned by the function

The following keys are returned by the array (let's assume in this example that the current date is July 16th 2015):

* "today-now" => A human-readable format with time : date_i18n( "j F Y - H:i:s").
* "today" => A human-readable format without the time ( "j F Y").
* "iso" -  The date in ISO format: `2015-07-16`
* "unix" - The equivalent Unix date representation, which looks like a long number.
* "isoweek" - The number of the week in ISO format.
* "current-year" - The current year : `2015`
* "current-year-string" - Returns an ISO date string matching the *beginning* of the current year: "2015-01-01"
* "current-year-end" - Returns an ISO date string matching the *end* of the current year: "2015-12-31 23:59"

### Example of use

This function is typically used if you want to query for some events relative to the current date.

#### Example 1

In this example, we query for upcoming events, starting from yesterday.

```php
if (function_exists('mem_date_of_today')) {
  $prefix_date_of_today = mem_date_of_today();
}
if (!empty($prefix_date_of_today)) {
  $prefix_unix_yesterday = ( $prefix_date_of_today["unix"] - DAY_IN_SECONDS );
  $prefix_date_yesterday = date_i18n( "Y-m-d", $prefix_unix_yesterday);
  // The Query			
  $prefix_events_query = new WP_Query( array(
    'posts_per_page' => 25,
    'meta_key'       => '_mem_start_date',
    'meta_value'     => $prefix_date_yesterday,
    'meta_compare'   => '>=',
    'orderby'        => 'meta_value',
    'order'          => 'ASC',
    'cat'            => '10,12,13', 
  ) ); 
}
```

[Here is a more complete example of the same code](https://github.com/cave12/cave12-wp/blob/7ca5933c7bd48f1650eca57dc6d999ff30543845/inc/mini-calendar.php), used in a custom WordPress theme.

#### Example 2

Advanced example, where the current date is used to exclude events from the far future, by filtering an array:

```php
// Remove events that are more than 30 days away.
// Define limit:
$future_limit = ( 30 * DAY_IN_SECONDS );
$mem_today = mem_date_of_today();
// Define limit in unix format
$future_limit_unix = ( $mem_today["unix"] + $future_limit );

// Filter $news_array, which is holding an array of events.
$news_array = array_filter( $news_array, 
  function($i) use ($future_limit_unix) { 
    return $i['start-date-unix'] <= $future_limit_unix; 
});
```

## mem_date_processing()

This function can help you to **create a human-readable format of the event date**. It takes care of many different possibilities: event _without_ end date, event _with_ end date, start and end date happening on different days, different months, different years... It also accommodates the fact that dates can be **fuzzy** (day and month information not being mandatory).

The function - [you can look at the code here](https://github.com/ms-studio/minimalistic-event-manager/blob/master/functions/date-function.php#L54) - returns an array holding a number of keys:

* "date" => $event_date, // Jeudi 19 septembre 2013
* "date-short" => $event_date_short,
* "date-basic" => $event_date_basic,
* "date-num" - numeric representation: 19.11.2013
* "start-iso" => $start_date_iso,
* "end-iso" => $end_date_iso,
* "start-unix" => $unix_start,
* "end-unix" => $unix_end,
* "date-year" => The year (can be a range such as 2012-2013)
* "start-year" => $start_year,
* "end-year" => $end_year,
* "is-future" => $event_is_future, // true or false
* "is-ongoing" => $event_is_ongoing // true or false

Here is a visual display of the conditional structure:

![schematic display of conditional structure](https://ms-studio.net/img/mem/mem-processing-vertical.png)
