You want to create an iCal feed, using the dates entered with the Minimalistic Event Calendar?

Here you can find some example code, developed for the website of concert venue [Cave12](https://www.cave12.org/). In this case, we want to display only upcoming events in the feed.

## Template page

In order to provide an iCal feed, we create a page template:

[page-templates/ical.php](https://github.com/cave12/cave12-wp/blob/master/page-templates/ical.php)

## Helper functions

In order to create the markup of that page, we create a function, `cave12_ical_output()`, which is defined here:

[functions/ical.php](https://github.com/cave12/cave12-wp/blob/master/functions/ical.php)

This makes use of a couple of helper functions:

- `c12_concerts()` : queries for posts, in : [functions.php](https://github.com/cave12/cave12-wp/blob/master/functions.php#L95)
- `c12_date_today()` : produces string used as filter criteria, in: [functions/pre-get-posts.php](https://github.com/cave12/cave12-wp/blob/master/functions/pre-get-posts.php#L80).
- `c12_date()` : wrapper around "mem_date_processing", in : [functions.php](https://github.com/cave12/cave12-wp/blob/master/functions.php#L144)
- `c12_future_permalink`: a helper function, only necessary because we may use posts with future publication date. In: [functions/pre-get-posts.php](https://github.com/cave12/cave12-wp/blob/master/functions/pre-get-posts.php#L64). Chances are that you don't need this and can use the regular get_permalink.