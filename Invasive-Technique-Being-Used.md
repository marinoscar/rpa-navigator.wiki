# Summary
In Blue Prism there is the option to use Invasive Techniques to identify elements in Win32 applications, when that option is enabled, there is a problem in the `Automate.exe` will cache interactions and without removing them from the collection where those are stored and run out of memory and crash the process and ultimately the session.

The rules makes sure that no variation 

# Configuration
No configuration values are available

# Implementation
Code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/BP/InvasiveTechniqueBeingUsed.cs)