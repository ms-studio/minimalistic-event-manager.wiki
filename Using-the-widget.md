The Minimalistic Event Manager includes a widget, named "Event List (MEM)". This widget allows you to display a list of events, in a way that is similar to the "Recent Posts" widget that is included in WordPress by default.

## Widget Options

The widget allows you to change the following options:

- **Title:** the widget title (which is optional).
- **Numbers of posts to display:** as it says. The default number is 5. This number is not directly parsed by WP_Query, hence "-1" as a shortcut for "all posts" won't work. 
- **Age of posts (in days)**: allows to set a "visibility limit" for past events. Default is 7. The lowest working number is 1, a value of 0 doesn't work.
- **Display past events?**: currently not used.
- **Post types to display**: this is directly passed to WP_Query. The default value is "post", but you could enter for instance: "page", or "post, page".