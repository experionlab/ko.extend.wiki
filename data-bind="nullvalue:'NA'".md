nullvalue is new bind handler to extend knockout js text binder (data-bind="text:Notes,nullvalue:'NA'")
Here no need to set null values via viewmodel

example
`data-bind="text:Notes,nullvalue:'NA'"`

> This bind handler will return NA if the Notes values is null or string empty