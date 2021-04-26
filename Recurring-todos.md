# Recurring todos
If you want a todo to repeat itself you need to add the `rec:` attribute to it.

### Example: Recurrence is set, but due date isn't
A todo that will recur every two weeks: `Example todo rec:2w`

As you can see this todo does not have a due date, but a recurrence. Once this todo is set complete, a duplicate will be created. The _recurrence time frame_ of two weeks will be added to the _date of completion_ which will then become the new due date of this todo. 

2. A todo with a due date and a recurrence will automatically create a duplicate once the due day has been reached. It will add the recurrence time frame to the former due date, which will then become the new due date.
3. If a todo has a due date and a recurrence but is set completed before the due date has been reached, a duplicate will be generated. The new due date will be the date of completion plus the recurrence time frame and not the former due date (plus the recurrence frame).