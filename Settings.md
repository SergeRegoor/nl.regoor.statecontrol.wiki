You can access the app's settings by selecting "State Control" in Homey's settings.
Check the examples in this wiki to see how you can apply settings.

## Groups
Groups can be managed in the "Settings" tab. Rooms, states and actions can be managed for each group, but cannot be shared between groups. You can use groups to separate states for different uses. For example, you can define a group "My house" and a group "Settings".

## Sections
For each group, you can manage a list of sections. A section can represent a room, or a variable with a state you want to manage.

## States
The states you manage represent the possible states your sections can have. For example, you can have states for the light in your room (off, manual, movement, etc), or states for your home (present, away, sleeping).
You can use states in your flow cards, either as a trigger when a state changes, or by setting a new state in the right column of the Homey flow editor. States can also be used as a condition flow card in the middle column of Homey's flow editor.

## Priority of states
In some cases you do not want the state of a section to be able to be overwritten with another state. You can use the Priority checkbox for this.
See the [light example](https://github.com/SergeRegoor/nl.regoor.statecontrol/wiki/Example-1:-lights-in-a-room) for a real-world example on how to use this.

## Actions
Besides the states of your sections and using them in your flows, you can define "actions". Actions can be triggerable, performable, or both. Use the checkboxes to define the action as such. Additionally, actions can optionally have follow-ups. See below for details.

### Triggerable actions
A triggerable action is an action that can be used as a flow card in the left column of Homey's flow editor.
When such an action is requested (either from a flow card, or by a follow-up), the trigger of the flow card is fired, and you can use it as a starting point for your flow.

### Performable actions
A performable action is an action that can be used as a flow card in the right column of Homey's flow editor, i.e. to execute an action. It is only of any use if follow-ups have been defined (see next paragraph), otherwise a performable action will not do anything.

### Follow-ups
Follow-ups are defined for an action, and enable you to do something when the action is performed. You can set both a follow-up state and/or a follow-up action, optionally provided with a delay in seconds.

Please note that if you define both a follow-up state and a follow-up action, the follow-up action will only be executed if the follow-up state could be set, with respect to priority. If no follow-up state is defined, the follow-up action will be triggered anyhow.

See the [light example](https://github.com/SergeRegoor/nl.regoor.statecontrol/wiki/Example-1:-lights-in-a-room) for a real-world example on how to use follow-ups.

