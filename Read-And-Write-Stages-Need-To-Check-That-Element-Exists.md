# Summary
Checks that all read and write stages that involved app modeler elements have a wait stage before the action is executed to prevent errors, that way the automation would had a timeout and a proper exception raised if the element is not available

# Configuration
No configuration values are available

# Implementation
Code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/ReadAndWriteNeedToHaveACheckItExists.cs)