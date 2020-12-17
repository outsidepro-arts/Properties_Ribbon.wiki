Here is description of every script file and what it performs definitely.
+ engine folder: the script's engine complex. It is not needs to be imported. It is not needs to be interested for usual user.
+ Decrease the value of selected property in the properties ribbon.lua - Changes the value of the selected property down. Works with properties of the "Adjustable" type.
+ Go to property [X] in the properties ribbon.lua - Selects property [X] in the active property layout. [X] is the property number. There are 10 files with corresponding numbers.
+ Increase the value of selected property in the properties ribbon.lua - Changes the value of the selected property up. Works with properties of the "Adjustable" type.
+ Next property in the properties ribbon.lua - goes to the next property after the current on the selected property layout.
+ Perform or toggle selected property in the properties ribbon.lua - Toggles or performs an action on the selected property. Works with properties such as "Toggleable" and "Performable".
+ Previous property in the properties ribbon.lua - Goes to the previous property of the current on the selected property layout.
+ Set Properties Ribbon to configuration properties and report them.lua - Sets a set of Configuration properties, with reporting about and reads out the last property that was last virtualized.
+ Set Properties Ribbon to track, master track, item or envelope properties depending on focus and report them.lua - Sets a set of Track properties, Master track properties, Item properties, or Envelope properties based on focus with reporting of this and announces the last property that was last virtualized. When the script is called again on a context that has already been loaded, it will start switching the layout categories, if any.