The home state example is an implementation to keep track of the state of your home, in regard to presence. We will set up three states: at home, away and sleeping. 

## Setting up
Add a section "Variables" in the app's settings. Add a section "Home" to the "Variables" tab. Add the following states: "At home", "Away", "Sleeping" and "On holiday".
Only the "On holiday" state has priority, so neither of the other states can overwrite the "Home" section's state.
Add the following actions:

| Action        | Triggerable   | Performable   | Follow-ups    |
| ------------- | ------------- | ------------- | ------------- |
| Awake         | Yes           | No            | None.         |
| Go to sleep   | Yes           | No            | None.         |
| Go away       | Yes           | No            | None.         |
| Come home     | Yes           | No            | None.         |
| Go on holiday | Yes           | No            | None.         |


## Flows
You need a way to trigger the different states. Below flows are based on my home, so you may not have these devices to trigger the states.

### Triggering flows
| Action        | Trigger       | Condition     | Do            |
| ------------- | ------------- | ------------- | ------------- |
| Wake up at 06:00 | The time is 06:00 | None. | Execute action "Awake" |
| Go to sleep at 01:00 | The time is 01:00 | None. | Execute action "Go to sleep" |
| Go to sleep when we tell Homey | We say "goodnight" | None. | Execute action "Go to sleep" |
| Go to sleep using remote | Remote control in bedroom is double clicked | None. | Execute action "Go to sleep" |
| Go away from home | Keypad armed | None. | Execute action "Go away" |
| Come home | Keypad disarmed | None. | Execute action "Come home" |
| Go on holiday| State of "Home" changed to "On holiday" | None. | Execute action "Go on holiday" |
Note: when we go on a holiday, we need to set the "Home" section's state manually to "On holiday".

### Performing flows

## Using the state