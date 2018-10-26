# Summary
Checks that the stages have a meaningful name, is not advisable to leave the default names for some stages, for example Read 1, Write3, Block 1, Exception 7, etc

# Configuration
The rule includes a few exclusions, for example _Anchor, Start, End, Note, Recover, Resume_ stages, this values can be overridden by providing a comma separated string with the name of the stages in the configuration setting  `NoDefaultNameOnStages.Exclusions`

# Implementation
The code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/NoDefaultNameOnStages.cs) 