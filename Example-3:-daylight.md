The daylight example is an easy implementation of keeping track when it's light or dark, which you can use in your flows.
Instead of checking sunrise/sundown using Homey's date/time flow card, you would use this app's state flow card as trigger or condition.

The benefit is that you would have only two flows to determine when it's light or dark, and that you can more easily manipulate the criteria regarding the transition from light to dark, and vice versa.

## Setting up
In the app settings, add a group "Variables" or something like that, which will contain our settings.
Add a section "Daytime" to the list of sections in the tab for the group you just made (or already have).
Add the states "Day" and "Night" to the respective list. Do not mark any of these states with priority.
No actions are needed for this example.

## Flows
Add two flows:
1. Trigger using Homey's default "sun rising" flow card, and add a State Control flow card to the right column of the type "Set state". In the "Set state" flow card, select the "Variables" group, the "Daytime" section, and the "Day" state.
2. Trigger using Homey's default "sun setting" flow card, and add a State Control flow card to the right column of the type "Set state". In the "Set state" flow card, select the "Variables" group, the "Daytime" section, and the "Night" state.

## Using the state
In any of your flows, you can use the "State" flow card to check if it's day or night.

## Extending the example



