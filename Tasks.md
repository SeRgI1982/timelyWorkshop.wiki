### **Task 1**

Put on the ShellView a TabControl with 3 tab items:
- Dashboard (DashboardView as a Content),
- Timesheet entries (TimesheetView as a Content),
- Reports (ReportsView as a Content).

In TimesheetView place DataGrid and assign to Timesheet entries (use Database.cs and TimelyService.cs)

DataGrid should contain 8 columns:
- Date of timesheet entry (Header - Date),
- Amount of working time (Header - Time spent),
- Project name (Header - Project),
- Title of timesheet entry (Header - Title),
- Description of timesheet entry (Header - Description),
- User name (Header - User)
- Edit button (Navigates to edition window),
- Delete button (Delete existing entry).

'Date' should have format 'dd.MM.yyyy'.
'Time spent' should be bolded and aligned to right - the format is 'hh:mm'.
'Project' and 'User' should be represented by DataGridComboBoxColumn.
'Edit' and 'Delete' should be represented by DataGridTemplateColumn.
Try to use Blend for VS or Visual Studio Designer.