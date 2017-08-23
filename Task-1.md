Put on the ShellView a TabControl with 3 tab items:
- Dashboard (DashboardView as a Content),
- Timesheet entries (TimesheetView as a Content),
- Reports (ReportsView as a Content).

### TimesheetView
In the Top-Left corner place Button 'Add'.<br />
Place DataGrid and assign to Timesheet entries (use Database.cs and TimelyService.cs)

DataGrid should contain 8 columns:
- Date of timesheet entry (Header - Date),
- Amount of working time (Header - Time spent),
- Project name (Header - Project),
- Title of timesheet entry (Header - Title),
- Description of timesheet entry (Header - Description),
- User name (Header - User)
- Edit button (Navigates to edition window),
- Delete button (Delete existing entry).

'Date' should have format 'dd.MM.yyyy'.<br />
'Time spent' should be bolded and aligned to right - the format is 'hh:mm'.<br />
'Project' and 'User' should be represented by DataGridComboBoxColumn.<br />
'Edit' and 'Delete' should be represented by DataGridTemplateColumn.<br />

Try to use Blend for VS or Visual Studio Designer.<br />

Hint: DataGrid columns are not represented in Visual Tree, so if you wish Bind ItemsSource to the ViewModel use something like this:

```xml
<DataGridComboBoxColumn.ElementStyle>
    <Style TargetType="{x:Type ComboBox}">
         <Setter Property="ItemsSource" 
                 Value="{Binding DataContext.Projects, 
                                 RelativeSource={RelativeSource FindAncestor, 
                                                                AncestorType={x:Type DataGrid}}}" />
    </Style>
</DataGridComboBoxColumn.ElementStyle>
```