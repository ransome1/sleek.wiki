If you want a todo to repeat itself you need to add the `rec:` attribute to it.

Looking at this example `Example todo rec:w`, you can see this todo doesn't have a due date, but a recurrence. Once this todo is set complete, a duplicate will be created. The _recurrence time frame_ of one week will be added to the _date of completion_ which will then become the new due date of this todo. For instance, if you mark this todo complete on the 2021-06-01, the duplicate will look like this: `2021-06-01 Example todo due:2021-06-08 rec:w`

### Business days
In this example a todo that will recur every fourth business day: `Example todo rec:4b`

Business days in sleek are defined from Monday to Friday, not Saturday and not Sunday. If you for instance create and complete the above mentioned todo on 2021-06-01, the due date of the now created duplicate set to the following Monday (`2021-06-01 Example todo due:2021-06-07 rec:4b`). If the recurrence would have been `rec:4d` (every fourth day) the due date would have been set to the next Saturday.