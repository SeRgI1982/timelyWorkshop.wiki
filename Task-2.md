### TimesheetEntryView

Create ValidationObject class which will be implemented INotifyDataErrorInfo interface.

Using DataAnnotations attributes create basic validations for the fields:
- ProjectId - filed is required
- WorkTitle - character length between 2 and 50.

Create Custom Validators:
- TimeSpent - time spent for specific Task (Work Title) can't be longer than 8 hours,
- DateStarted - time spent on Sunday can't be longer than 2 hours.

Validate data before Add/Update timesheet entry (operation can be done only if data are valid).

Create custom ErrorTemplate - the red circle should be visible when validation fails.
ToolTip should present error message.
(hint: http://www.nbdtech.com/Blog/archive/2010/07/05/wpf-adorners-part-3-ndash-adorners-and-validation.aspx)