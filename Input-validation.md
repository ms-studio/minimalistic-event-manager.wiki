The MEM plugin performs the following input validation:

* The number of the day cannot be larger than 31.
* The year must be between 1000 and 9999.
* Hours must be between 00 and 23, Minutes between 00 and 59.

Auto-correction is applied if the user enters only the hours, but not the minutes. In this case, the minutes field is populated with "00" upon save.

If you want to avoid input validation, because you need to enter dates in some specific format (years before 1000 or after 9999, or any other format), you can enable the **alpha** mode.

See [[Plugin options]] for more information.