Here is description of every script file and what it performs definitely.
+ <code>engine</code> folder: the script's engine complex. It is not needs to be imported. It is not needs to be interested for usual user.
### Required files ###
+ <code>Decrease the value of selected property in the properties ribbon.lua</code> - Changes the value of the selected property down. Works with properties of the "Adjustable" type.
+ <code>Increase the value of selected property in the properties ribbon.lua</code> - Changes the value of the selected property up. Works with properties of the "Adjustable" type.
+ <code>Next category of active layout in the properties ribbon.lua</code> - goes to the next category on current layout if available.
+ <code>Next property in the properties ribbon.lua</code> - goes to the next property after the current on the selected property layout.
+ <code>Perform or toggle selected property in the properties ribbon.lua</code> - Toggles or performs an action on the selected property. Works with properties such as "Toggleable" and "Performable".
+ <code>Previous category of active layout in the properties ribbon.lua</code> - goes to previous category on current layout if available.
+ <code>Previous property in the properties ribbon.lua</code> - Goes to the previous property of the current on the selected property layout.
+ <code>Set Properties Ribbon to configuration properties and report them.lua</code> - Sets a set of Configuration properties, with reporting about and reads out the last property that was last virtualized.
+ <code>Set Properties Ribbon to track, master track, item or envelope properties depending on focus and report them.lua</code> - Sets a set of Track properties, Master track properties, Item properties, or Envelope properties based on focus with reporting of this and announces the last property that was last virtualized.
### Non-required files ###
These scripts allow you to extend your layout as needed. They are not required for the correct or recommended performance of the complex, so you yourself can choose which functionality you need, optionally choosing scripts from this section.
+ <code>Go to property [X] in the properties ribbon.lua</code> - Selects property [X] in the active property layout. [X] is the property number. There are 10 files with corresponding numbers.
+ <code>Set Properties Ribbon to color composition properties and report them.lua</code>: Activates the color composition properties layout. By choosing or composing a color in this layout, you can later colorize with this color elements that support coloring.
+ <code>Set Properties Ribbon to editor selection properties and report them.lua</code>: Activates the editor selection layout for the selected items. The property layout is divided by two categories: Bild-in editors and External editors. It can help in freeing up a bunch of hotkeys for invoking certain editors.
+ <code>Set Properties Ribbon to item insertion properties and report them.lua</code>: activates the layout containing all kinds of actions for adding items. Can help in releasing hotkeys.
+ <code> SetProperties Ribbon to preferences selection properties and report them.lua</code>: Activates the layout of the REAPER settings actions and some extensions. Can help free up a lot of keyboard shortcuts.
+ <code>Set Properties Ribbon to status properties and report them.lua</code>: Activates a layout with states and actions of various options, areas/panels and windows. Can help free up a lot of keyboard shortcuts.
+ <code>Set Properties Ribbon to track insertion properties and report them.lua</code>: Activates a layout containing multiple actions for adding tracks. Can help free up a lot of keyboard shortcuts.