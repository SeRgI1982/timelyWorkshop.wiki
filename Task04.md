In this Task we will create a custom control which will be represent Add Button. <br />
To achieve it we will suggest on Floating Action Button ([Material Design](https://material.io/guidelines/components/buttons-floating-action-button.html#buttons-floating-action-button-floating-action-button))

Floating Action Button
- contains Path which is a PART of the control,
- derives on Control,
- expose Dependency Properties:
  - Command,
  - Geometry,
- animates (rotates) when mouse is over the control,
- shrinks when is pressed.

An introduction to the topic of building custom control is [here](https://www.wpftutorial.net/HowToCreateACustomControl.html). <br />
A good explanation how WPF looking for ControlTemplates and Styles for Custom Controls is [here](https://stackoverflow.com/questions/1228875/what-is-so-special-about-generic-xaml).