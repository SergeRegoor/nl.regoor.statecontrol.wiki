# The goal
Switching lights on and off in your flows is easy, you don't need State Control for that. When you have multiple devices (motion sensors, switches, speech, remotes) it gets a bit more complicated, especially when some devices should be overruling to others. For example, flicking the wall switch should have more priority than a motion sensor. For example, when you switch on the lights using speech, you probably don't want to have the lights switch off when the motion sensor does not detect motion anymore.

As a secondary goal, personally I dislike having many flows that interact with the same devices. For example, I used to have 4 flows which switch on the light in my kitchen (motion detected, wall switch, speech, coming home when it's dark). When I wanted to enforce the dimming level, I needed to change all 4 flows. With the lighting solution in this example, I would only need to interact with the dimmer device once in a single flow, to turn on the dimmer with the desired dimming level.

# The steps for settings and flows
This example breaks down all settings and flows you will need for the lighting example. Here below is a short breakdown of what we're going to do.

### 1. Sections, states, actions and triggers
First we will create a section for our room, and create the states we want for the room. Then we will configure the actions and triggers we will need.
Note: when you're moving on to the second room, you don't need to add the states, actions and triggers again! Just add a section for the second room (and the third, etc). So you can re-use the states, actions and triggers.

### 2. Flows
After we've done the basic configuration, we can set up our flows.
Note: for the second room you need to add similar flows, as the flows do the actual interaction with your devices.

### 3. Events
Once the flows are set up, we can move on to the events. You see, with only the basic configuration and the flows, nothing will happen. That's because we haven't specified when the states should change, or when actions/triggers come into play.
Note: for the second room, you don't need to add events! You can re-use the ones you already have.

# 1. The settings you need in State Control
Head over to the app's settings to start with the basic settings we need to make.

### 1.1. Group
Add a group for the rooms in your home, if you haven't done so already. In my case I've added a group "Kamers" ("rooms" in Dutch). I've enabled the checkbox for events for this group.

### 1.2. States
I've added the following states in the "States" tab:

1. "Licht uit" (translates to "Lights off"): the state for a room when the lights are off.
2. "Licht handmatig" (translates to "Lights manual"): the state when the lights are on, and have been switched on manually. This state has priority, because we don't want the lights to be switched off automatically when no more movement has been detected.
3. "Licht beweging" (translates to "Lights movement"): the state when the lights are on, and have been switched on automatically when movement has been detected. We don't want this state to have priority.

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-settings-states.jpg)

### 1.3. Section
Add a section for each room. In the screenshot you can see the sections I have for the following rooms: "Keuken", "Eetkamer", "Zitkamer" and "Slaapkamer" (translate to "Kitchen", "Dining room", "Sitting room" and "Bed room").
In this example we will focus on the section "Keuken" ("Kitchen").

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-settings-sections.jpg)

### 1.4. Flow actions
We need flow actions to be able to execute in our flows. I've added the following actions:

1. "Licht beweging aan" (translates to "Light movement on"): we will execute this action when movement has been detected.
2. "Licht beweging uit" (translates to "Light movement off"): this will be executed when no more movement has been detected.
3. "Licht handmatig aan" (translates to "Light manually on"): executed when we flick the wall switch, or when we tell Homey to switch on the lights.
4. "Licht handmatig uit" (translates to "Light manually off"): executed when we flick the wall switch, or when we tell Homey to switch off the lights.

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-settings-actions.jpg)

### 1.5. Flow triggers
We need flow triggers to be able to use in our flows, to determine when something needs to be done. I've added the following triggers:

1. "Doe licht aan" (translates to "Put on the lights"): when State Control decides the lights need to be physically switched on, this trigger is used. We will use it later in a flow.
2. "Doe licht uit" (translates to "Put off the lights"): when State Control decides the lights need to be physically switched off, this trigger is used. We will use it later in a flow.

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-settings-triggers.jpg)

# 2. Flows

### 2.1. Motion has been detected
When movement has been detected and it's dark, execute the action "Licht beweging aan" ("Light movement on") for the room "Keuken" ("Kitchen"). See the [daylight example](https://github.com/SergeRegoor/nl.regoor.statecontrol/wiki/Example-3:-daylight) for the "sun is down" state.

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-flow-movement-armed.jpg)

### 2.2. Motion has not been detected anymore
When movement has not been detected anymore and it's dark, execute the action "Licht beweging uit" ("Light movement off") for the room "Keuken" ("Kitchen"). See the [daylight example](https://github.com/SergeRegoor/nl.regoor.statecontrol/wiki/Example-3:-daylight) for the "sun is down" state.

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-flow-movement-disarmed.jpg)

### 2.3. Switch on using a switch
When the dimmer has been switched on, execute the action "Light handmatig aan" ("Light manually on") for the room "Keuken" ("Kitchen").

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-flow-switch-on.jpg)

### 2.4. Switch off using a switch
When the dimmer has been switched off, execute the action "Light handmatig uit" ("Light manually off") for the room "Keuken" ("Kitchen").

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-flow-switch-off.jpg)

### 2.5. Switch on using speech
When we tell Homey to switch on the light, execute the action "Light handmatig aan" ("Light manually on") for the room "Keuken" ("Kitchen"). So we are re-using the action!

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-flow-speech-on.jpg)

### 2.6. Switch off using speech
When we tell Homey to switch off the light, execute the action "Light handmatig uit" ("Light manually off") for the room "Keuken" ("Kitchen"). So we are re-using the action!

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-flow-speech-off.jpg)

### 2.7. Switching on the lights when needed
So up until now, we haven't specified when the dimmer actually needs to go on. That's where the triggers we've configured come into play. In this flow we check when the trigger "Doe licht aan" ("Put on the lights") is fired, and accordingly, switch on the actual dimmer device.

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-flow-light-on.jpg)

### 2.8. Switching off the lights when needed
The same goes for when the lights need to be switched off. In this flow we check when the trigger "Doe licht uit" ("Put off the lights") is fired, and accordingly, switch off the actual dimmer device.

![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-flow-light-off.jpg)

# 3. The Magic: using the events!
So up until now, we haven't specified anywhere when the states actually need to change, or when actions and triggers come into play. That's where events kick in.

We specify the events in the app's settings as follows, and as you can see in the screenshot below.

### 3.1. Light on based on movement
When the action "Licht beweging aan" ("Light movement on") is executed from a flow, do two things:

* Set the state to "Licht beweging" ("Lights movement").
* Trigger "Doe licht aan" ("Put on the lights").

Note: when the current state is "Light handmatig" ("Lights manual"), this event will not fire! That is because this event tries to set the state to a new state which does not have priority, while the current state does have priority. As a consequence, the trigger will also not be fired.

### 3.2. Light off based on movement
When the action "Light beweging uit" ("Light movement off") is executed from a flow, do two things:

* Set the state to "Licht uit" ("Lights off").
* Trigger "Doe licht uit" ("Put off the lights").

Note: when the current state is "Light handmatig" ("Lights manual"), this event will not fire! That is because this event tries to set the state to a new state which does not have priority, while the current state does have priority. As a consequence, the trigger will also not be fired.
The result: lights will not switch off when no movement is detected anymore, in the case we've switched on the light manually using a switch, or speech.

### 3.3. Manually switching on lights
When the action "Licht handmatig aan" ("Light manually on") is executed from a flow, do two things:

* Set the state to "Licht handmatig" ("Lights manual").
* Trigger "Doe licht aan" ("Put on the lights").

### 3.4. Manually switching off lights
When the action "Licht handmatig uit" ("Light manually off") is executed from a flow, do two things:

* Set the state to "Licht uit" ("Lights off"). We set this state without respecting the priority (hence the asterisk).
* Trigger "Doe licht uit" ("Put off the lights").

Important: for this event we enable the checkbox to do not respect the priority of the state. Consider the situation where we've manually switched on the light, and now we want to switch it off. Because the manual state has priority and the off state does not, this event would NOT be fired. When we enable this checkbox, the event will be fired anyway, and we can set the state and execute our trigger (which will in turn run the flow which will switch off our dimmer).
 
### 3.5. Screenshot
![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/light-settings-events.jpg)
