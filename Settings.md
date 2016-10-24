You can access the app's settings by selecting "State Control" in Homey's settings.
Check the examples in this wiki to see how you can apply settings.

# Groups
Groups can be managed in the "Settings" tab. Rooms, states and actions can be managed for each group, but cannot be shared between groups. You can use groups to separate states for different uses. For example, you can define a group "My house" and a group "Settings".

# Sections
For each group, you can manage a list of sections. A section can represent a room, or a variable with a state you want to manage.

# States
The states you manage represent the possible states your sections can have. For example, you can have states for the light in your room (off, manual, movement, etc), or states for your home (present, away, sleeping).
You can use states in your flow cards, either as a trigger when a state changes, or by setting a new state in the right column of the Homey flow editor.

## Priority of states
In some cases you do not want the state of a section to be able to be overwritten with another state. You can use the Priority checkbox for this.
See the [light example](https://github.com/SergeRegoor/nl.regoor.statecontrol/wiki/Example-1:-lights-in-a-room) for a real-world example on how to use this.

# Actions


## Follow-ups


