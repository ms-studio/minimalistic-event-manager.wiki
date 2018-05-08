Before you begin with modifying your theme's code, you have to define how you want to use the MEM plugin on your site. This will determine how deeply you need to modify your theme.

Here are a few points you need to clarify.

## Visibility of event dates

Where do you want your events to be visible:

* On the individual posts?
* On the front page?
* On the archive pages (categories, tags, years...)?
* In the RSS feed?
* In the .icalendar feed?

## Handling Archives

How should the **listing order** of the archives be affected? Should the order be determined by the publication date (default WP behavior), or by the event date?

- **Option 1:** you can keep the standard WP way, listing your posts by publication date.
- **Option 2:** you have to change the listing order, so that you use the event date instead.

For **option 2**, this is a deep change and forces you to take some other decisions:

How do you treat posts **without event date**?

- **Option 2.1:** you don't display them at all in the archives.
- **Option 2.2:** you display them _after_ the posts that have event dates (you will need to use a second loop).
- **Option 2.3:** you display everything, with an order based on the event date **and/or** the publishing date. This will be the most complex scenario: you have to run two loops, feed the results into an array, sort the array, then output everything.

For some code examples of option 2.3, you can [have a look at this custom theme](https://bitbucket.org/ms-studio/picto/src/master/functions/agenda.php).