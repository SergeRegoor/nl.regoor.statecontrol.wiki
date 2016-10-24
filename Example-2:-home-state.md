The home state example is an implementation to keep track of the state of your home, in regard to presence. We will set up four states: at home, away, sleeping and on holiday.

## Setting up
Add a section "Variables" in the app's settings. Add a section "Home" to the "Variables" tab. Add the following states: "At home", "Away", "Sleeping" and "On holiday".
Only the "On holiday" state has priority, so neither of the other states can overwrite the "Home" section's state.
Add the following actions:

| Action        | Triggerable   | Performable   | Follow-ups    |
| ------------- | ------------- | ------------- | ------------- |
| Awake         | Yes           | No            | Set state to "At home". |
| Go to sleep   | Yes           | No            | Set state to "Sleeping". |
| Go away       | Yes           | Yes           | Set state to "Away". |
| Come home     | Yes           | No            | Set state to "At home". |
| Go on holiday | Yes           | No            | Execute action "Go away" (delay of 5 minutes), and state to "On holiday" (delay of 1 hour) |

## Triggering flows
These flows will trigger based on time, devices, etc and will execute actions from the State Control app.

| Flow          | Trigger       | Do            |
| ------------- | ------------- | ------------- |
| Wake up at 06:00 | The time is 06:00 | Execute action "Awake" |
| Go to sleep at 01:00 | The time is 01:00 | Execute action "Go to sleep" |
| Go to sleep when we tell Homey | We say "goodnight" | Execute action "Go to sleep" |
| Go to sleep using remote | Remote control in bedroom is double clicked | Execute action "Go to sleep" |
| Go away from home | Keypad armed | Execute action "Go away" |
| Come home | Keypad disarmed | Execute action "Come home" |
| Go on holiday| State of "Home" changed to "On holiday" | Execute action "Go on holiday" |

Note: when we go on a holiday, we need to set the "Home" section's state manually to "On holiday" in Homey's web interface.

## Performing flows
These flows will be executed when the triggerable actions from the State Control app are triggered.

| Flow          | Trigger       | Condition     | Do            |
| ------------- | ------------- | ------------- | ------------- |
| Awake         | Action "Awake" is triggered | None | Switch on heating |
| Sleep         | Action "Go to sleep" is triggered | None | Switch off heating, switch off all lights (some with a delay), lock the door |
| Set alarm     | Action "Go away" is triggered | None | Switch off heating, switch off all lights |
| Disable alarm | Action "Come home" is triggered | None | Switch on heating (if daytime), switch on light in hallway, unlock the door |
| Go on holiday | Action "Go on holiday" is triggered | None | Send push message "Have a good trip!"|

Note: see that we don't explicitely do anything when we go on holiday. We let the follow-up action do the work for us!

## Additional flows

1. If movement is detected when the state is "Away" or "On holiday", sound the sirens, switch on/off all lights repeatedly, send an e-mail, send a push message.
1. Only switch on lights based on movement if the state is "At home" or "Sleeping".

Note: if the state is "On holiday", none of the above flows will be triggered. This is because we've set the "On holiday" state as priority, which means it can't be overwritten by other states.