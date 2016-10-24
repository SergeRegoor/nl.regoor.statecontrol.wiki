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
| Switch on | Yes  | No | None |
| Switch off | Yes | No | None |
| Movement armed | No | Yes | Set state to "Lights movement", set action to "Switch on". No delay. |
| Movement disarmed | No | Yes | Set state to "Lights off", set action to "Switch off". No delay. |
| Manually on | No | Yes | Set state to "Lights manual", set action to "Switch on". No delay. |
| Manually off | No | Yes | Set state to "Lights manual", set action to "Switch off". No delay. Add a second follow-up with a delay of 60 seconds, which sets the state to "Lights off". |

## Triggering flows

## Performing flows

## Additional flows