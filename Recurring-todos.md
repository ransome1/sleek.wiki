If you want a todo to repeat itself you need to add the `rec:` attribute to it. Possible values are
* `d` (daily)
* `b` (each business day)
* `w` (weekly)
* `m` (monthly)
* `y` (anually)

A more precise configuration is also possible, for instance `rec:3m` which means every 3rd month.

Looking at this example `Example todo rec:w`, you can see this todo doesn't have a due date, but a recurrence of `w` which means one week. Once this todo is set complete, a duplicate will be created. The _recurrence time frame_ of one week will be added to the _date of completion_ which will then become the due date of the new todo. For instance, if you mark this todo complete on the 2021-06-01, the duplicate will look like this: `2021-06-01 Example todo due:2021-06-08 rec:w`

### Business days
In this example a todo that will recur every fourth business day: `Example todo rec:4b`

Business days in sleek are defined from Monday to Friday, not Saturday and not Sunday. If you for instance create and complete the above mentioned todo on 2021-06-01, the due date of the now created duplicate set to the following Monday (`2021-06-01 Example todo due:2021-06-07 rec:4b`). If the recurrence would have been `rec:4d` (every fourth day) the due date would have been set to the next Saturday.

### Strict recurrences based on due date instead of date of completion
Per default and as described above the recurrence time frame will be added to the date of completion. You can also define a strict recurrence, where the recurrence time frame is not added to the completion date, but instead to a formerly defined due date. In this example `Example todo due:2021-11-11 rec:+w` the recurrence time frame of one week will strictly be added to the due date (2021-11-11) and not on the date of completion.