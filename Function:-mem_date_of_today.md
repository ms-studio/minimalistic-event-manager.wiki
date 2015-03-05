The mem_date_of_today() function has been added in version 1.0.5 of the plugin.

It will return the current date (based on the time of your web server), as a php array that holds different formats.

This is the code of the function:

```php
function mem_date_of_today() {

   // current year info
   $mem_current_year = date("Y");
   
   // build the array that will be returned:
   $mem_dates_array = array(
       "today-now" => date_i18n( "j F Y - H:i:s"),
       "today" => date_i18n( "j F Y"),
       "iso" => date("Y-m-d"),
       "unix" => strtotime( date("Y-m-d") ),
       "isoweek" => date("W"),
       // current year info
       "current-year" => $mem_current_year,
       "current-year-string" => $mem_current_year . "-01-01",
       "current-year-end" => $mem_current_year . "-12-31 23:59",
   );
   
   return $mem_dates_array;
   
}
```