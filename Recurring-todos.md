# Recurring todos
If you want a todo to repeat itself you need to add the `rec:` attribute to it.

### Example 1: Recurrence is set, but due date isn't
A todo that will recur every two weeks: `Example todo rec:2w`

As you can see this todo does not have a due date, but a recurrence. Once this todo is set complete, a duplicate will be created. The _recurrence time frame_ of two weeks will be added to the _date of completion_ which will then become the new due date of this todo. For instance, if you mark this todo complete on the 2021-04-26, the duplicate will look like this: `Example todo due:2021-05-10 rec:2w`

### Example 2: Recurrence and due date are set
A todo that will recur every two weeks starting on a specific due date: `Example todo due:2021-04-26 rec:2w`

In this example a duplicate of the todo will be created automatically once the due day has been reached. The `recurrence time frame` will thereby be added to the `former due date`. The duplicate will then be `Example todo due:2021-05-10 rec:2w`
