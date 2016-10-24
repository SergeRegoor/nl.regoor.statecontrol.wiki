The home state example is an implementation to keep track of the state of your home, in regard to presence. We will set up three states: at home, away and sleeping. 

## Setting up
Add a section "Variables" in the app's settings. Add a section "Home" to the "Variables" tab. Add the following states: "At home", "Away", "Sleeping" and "On holiday".
Only the "On holiday" state has priority, so neither of the other states can overwrite the "Home" section's state.
Add the following actions:

## Flows
You need a way to trigger the different states. Below flows are based on my home, so you may not have these devices to trigger the states.

### Triggering flows
| Action        | Trigger       | Condition     | Do            |
| ------------- | ------------- | ------------- | ------------- |
| Wake up at 06:00 | The time is 06:00 |  | Execute action "Awake" |
| Go to sleep at 01:00 | The time is 01:00 |  | Execute action "Go to sleep" |
| Go to sleep when we tell Homey | We say "goodnight" |  | Execute action "Go to sleep" |

### Performing flows

## Using the state