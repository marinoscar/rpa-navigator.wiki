# Summary
Navigation stages need to be followed by a wait stage to ensure that the action is properly completed and prevent unwanted behaviors that can be caused by different circumstances on the environments and ensure the bot works consistently.

The current implementation would check for a wait stage after the navigate and will ignore anchors

# Configuration
No configuration values are available

# Implementation
Code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/NavigateShouldFollowWait.cs) 