Here is order of action which help to understand the using paradigm the Properties Ribbon scripts complex.

## General purpose of the complex ##
The Properties Ribbon complex is designed to report the properties of the track, master track, item and envelope point (the latter has not yet been implemented), as well as changing them. The script also involves programming your own cases of properties and activating them using separate scripts.

## Step by step use ##
If you want to view or change the value of any property of a track, master track or item, read the steps below

### 1 ###
Select or touch the appropriate element in your REAPER project.

### 2 ###
Run the <code>Set Properties Ribbon to track, master track, item or envelope properties depending on focus and report them.lua</code> script to define the current context of the element and load the properties layout for. The Properties Ribbon will tell you which layout is currently loaded.

### 3 ###
Using the <code>Next property in the properties ribbon.lua</code> and <code>Previous property in the properties ribbon.lua</code> scripts check out the current layout of element properties.

#### 3.1 ####
If you remember the position of the property in the layout, you can quickly jump to this property using the scripts <code>Go to property [N] in the properties ribbon.lua</code> where <code>[N]</code> is the ordinal number of the property.

The Properties ribbon will always prefix the property value with the type of element for which these properties are as well as the element number. For example if you hear the message &lsquo;Track 1 volume 0.0 dB&rsquo; it means that the current element whose property value is being reported is a track, and the property will report the volume value for track 1.

### 4 ###
Some properties layouts have categories:

#### 4.1 ####
track properties have three categories: Visual properties, Playback properties, and Recording properties.

#### 4.2 ####
Item properties have three categories: Visual properties, Item properties, and Current take properties.

You may Switch the layout category by running the <code>Next category of active layout in the properties ribbon.lua</code> to go to the next category or <code>Previous category of active layout in the properties ribbon.lua</code> to go to previous category. If there are no categories in this layout, the script will inform you about this.

### 5 ###
When you have found the property you need using the scripts specified in steps 3 and 4 and been hear with their value, you can change it:
#### 5.1 ####
If the Properties ribbon tells you &lsquo;Adjust this property to ...&rsquo; or &lsquo;Adjustable&rsquo; in the tooltip, this property is changed using scripts <code>Increase the value of selected property in the properties ribbon.lua</code> up and <code>Decrease the value of selected property in the properties ribbon.lua</code> down.
#### 5.2 ####
If the Properties ribbon tells you &lsquo;Toggle this property to ...&rsquo; or &lsquo;Toggleable&rsquo; in the tooltip, then this property is changed using the script <code>Perform or toggle selected property in the properties ribbon.lua</code>.
#### 5.3 ####
If the Properties ribbon tells you &lsquo;Perform this property to ...&rsquo; or &lsquo;Performable&rsquo; in the tooltip, then this property is executed using the script <code>Perform or toggle selected property in the properties ribbon.lua</code>.

properties can be of double types. This means that scripts from all three sub-steps can be applied to them. In the detailed tooltip, each sentence refers to what can be done with these properties, while in the short tooltip, they will simply be listed separated by commas.
Each change is accompanied by a message of the new value of this property. The change will be written to the Reaper's undo point with this message, so if you changed this property by mistake, simply undo the action.

### 6 ###
Step 2 is not always required. If you don't want to change the property layout to a new one, don't do it. For example, if you are currently working with the balance of tracks and quickly move between them, you do not need to do step 2 every time. You can just do steps 3, 4 and 5. There are times when we can work with editing an item, but balance and change the properties of a track and vice versa.

### 7 ###
Scripts of step 5 can be executed without explicitly moving to the desired property from step 3. If, for example, you pan tracks, you can once set the focus of the script to the Pan property with point 3, then move to the desired tracks and call the scripts from step 5.1 ...


## Script configuration ##
Properties ribbon can be customized according to your wishes. You can customize the level of prompts (beginner, short, and nothing), as well as expose the steps of changing properties with specific values, for example, properties in decibels, percentage values, and so on. Run the <code>Set Properties Ribbon to configuration properties and report them.lua</code> script to activate the properties layout of the complex settings and interact with the layout in the same way as with the properties of a track, item, etc. When you're done setting up the script, just activate the script to go to the properties layout, for example from step 1 of step by step use.
By default, the script supports both single selected items and selected groups. For example, you can select 5 tracks or items and change their volume in bulk. If you don't need this, you can turn it off in the Ribbon's Properties configuration properties layout.
If you disable support for multi-selection, the track properties will interact with the last touched track and the item properties with the first selected item.