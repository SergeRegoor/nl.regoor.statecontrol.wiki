The lights example is actually the reason why I wrote this app. In my situation at home I needed a lot of flows and variables to make sure everything was optimal.
Note: below example is for a single room. In my case I repeated the settings and flows for each room.

## The situation
### Switching on the light
1. Movement, but only when it's dark
2. Flick of the wall switch
3. Speak to Homey
4. Use a remote

### Switching off the light
1. No more movement, but only when it's dark
2. Flick of the wall switch
3. Speak to Homey
4. Use a remote

### Considerations and issues
1. We do not want the light to switch off based on movement, when we've manually switched it on using a wall switch, speech or a remote.
2. We do not want movement to trigger the lights back on, just after we've switched it off manually. Movement may trigger the light back on again after a minute or so.

## Setting up
Add a section "Rooms" in the app's settings. Add a section "Living room" to the "Rooms" tab. Add the following states: "Lights off", "Lights manual" and "Lights movement".
Only the "Lights manual" state has priority, so neither of the other states can overwrite the "Living room" section's state light state.
Add the following actions:

| Action        | Triggerable   | Performable   | Follow-ups    |
| ------------- | ------------- | ------------- | ------------- |
| Switch on | Yes  | No | N/A |
| Switch off | Yes | No | N/A |
| Movement armed | No | Yes | Set state to "Lights movement", set action to "Switch on". No delay. |
| Movement disarmed | No | Yes | Set state to "Lights off", set action to "Switch off". No delay. |
| Manually on | No | Yes | Set state to "Lights manual", set action to "Switch on". No delay. |
| Manually off | No | Yes | Set state to "Lights manual", set action to "Switch off". No delay, do not respect priority. Add a second follow-up with a delay of 60 seconds (and without respecting priority), which sets the state to "Lights off". |

## Triggering flows
These flows will trigger based on time, devices, etc and will execute actions from the State Control app.

| Flow          | Trigger       | Condition     | Do            |
| ------------- | ------------- | ------------- | ------------- |
| Movement armed | Motion sensor arms | It's dark outside | Perform action "Movement armed" |
| Movement disarmed | Motion sensor disarms | It's dark outside | Perform action "Movement disarmed" |
| Wall switch on | Dimmer switched on | N/A | Perform action "Manually on" |
| Wall switch off | Dimmer switched off | N/A | Perform action "Manually off" |
| Speech on | Something was said to Homey | Speech phrase contained "light" and "on" | Perform action "Manually on" |
| Speech off | Something was said to Homey | Speech phrase contained "light" and "off" | Perform action "Manually off" |

Note: the movement disarm flow will not actually change the state of the light to "off", when the current state is "manual". This is because the manual state has a priority.

As you can see, we do not directly control the dimmer in the room based on movement, a switch, or speech. We simply execute the actions from our settings. In the next section, you'll see how the actions translate to controlling the devices.

## Performing flows
| Flow          | Trigger       | Condition     | Do            |
| ------------- | ------------- | ------------- | ------------- |
| Must switch on light | Action "Switch on" is triggered | We're awake | Switch on dimmer, and set intensity to 100. |
| Must switch on light (night) | Action "Switch on" is triggered | We're sleeping | Switch on dimmer, and set intensity to 20. |
| Must switch off light | Action "Switch off" is triggered | N/A | Switch off dimmer, and (re)set intensity to 100. |

I've created a differentiation between awake/sleeping, so movement will trigger a soft light when we plunder the fridge in the middle of the night, or have to go to the bathroom. In this it's easier on the eyes, we fall to sleep faster, and the wife won't wake up (just to be quiet when ransacking the fridge).
Tip: you can use another state to keep track of awake/sleeping/etc. See the [home state example](https://github.com/SergeRegoor/nl.regoor.statecontrol/wiki/Example-2:-home-state)

## Additional flows