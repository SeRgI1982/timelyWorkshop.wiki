### TimesheetEntriesView

Change the look&feel of column buttons (Edit, Delete)
Using Visual Studio Blend, create a copy of Button Style.
Remove all useless borders and rectangles and put an appropriate Path.
Path should get Geometry value from Button.Tag property <br />
(you can find awesome Bezier Curves [here](http://modernuiicons.com/))

Visual States

Change the background of Button to the Red (after half a second) when mouse is over the button.
The Background should come back to the default value when mouse is outside the button <br />
(take a look on default visual states - [Button States](https://msdn.microsoft.com/en-us/library/cc278069(VS.95).aspx).

ControlTemplate Triggers

Change the scale of Path to 0.95 when button is pressed <br />
(you will find [here](http://www.wpf-tutorial.com/styles/trigger-datatrigger-event-trigger/) an info about WPF Triggers).

Extract all common styles.

Create AttachedProperty ToolTipHint.Message which will set the value Control.Tag property (attach to edit button).
Create Behavior which will change the value of Control.Tag property (Loaded event) (attach to delete button). 

Edit Row control template and using DataTemplateSelector (ProjectId) change row background.