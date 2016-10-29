The simplest form of using State Control is for keeping track of states that do not have any event logic connected to it.
In this case I want to know when it is dark or when it is light, to be able to use as a condition for lighting flows.

In the State Control app settings I defined the following:

1. Added a group "Sun" (de-selecting the checkbox for events)
2. Added the states "Sun up" and "Sun down" (both without having priority)
3. Added the section "Sun" for the group "Sun"

That's it! Now we need to make two flows, so we can set the states. In my case I'm making use of the [Sunrise app](https://apps.athom.com/app/com.cyclone-software.sunrise) by Marcel Timmermans.

## Flow 1: Sunrise
I trigger this one at the end of the sunrise cycle, to include the full dawn. In the right column, you see I set the state.
![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/daylight-flow-sunup.jpg)

## Flow 2: Sunset
I trigger this one at the start of the sunset cycle, to include the full dusk. In the right column I'm setting the new state again.
![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/daylight-flow-sundown.jpg)

## Using the state as condition in another flow
Here you can see how I use the state in another flow, in the middle column, to check if the lights should be activated by movement. The lights are activated in the right column using State Control actions. See the [light example](https://github.com/SergeRegoor/nl.regoor.statecontrol/wiki/Example-1:-lights-in-a-room) on how to do that.
![](https://github.com/SergeRegoor/nl.regoor.assets/blob/master/wiki/nl.regoor.statecontrol/daylight-flow-using.jpg)
