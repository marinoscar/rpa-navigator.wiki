# Summary
Checks that a queue item that is marked as exception has been tagged with the exception type before the `Mark As Exception` action is invoked. is critical that all queue items that are marked as exception have a valid exception type in the form of a tag assign to them

# Configuration
No configuration values are available

# Implementation
Code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/TagQueueItemOnException.cs)