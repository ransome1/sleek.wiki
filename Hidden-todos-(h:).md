If you want to create a todo which is hidden in the todo list, but makes its attributes (contexts, projects, etc.) available to the _autocomplete function_ or the _attribute drawer_ you need to append the `h:1` attribute to the todo.

Hidden todos can be made visible using the `Hidden todos` toggle in the _filter drawer_.

### Example
`Hidden todo h:1 +Project @Context` will not be shown in the todo list. But it will create one project and one context that are now available in the _attribute drawer_ and can be selected in the _autocomplete function_.
