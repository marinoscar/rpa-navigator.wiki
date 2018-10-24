# Summary
Checks that the number of stages in a page is reasonable, the rule will look for all stages and increase the counter with the exception of Anchor, Note, Start, End, Code Blocks, Data Items. The idea of this rule is to make sure the pages implemented are reasonably readable.

# Configuration
By default the max number of stages is configured as 30, you can override this behavior by creating a new application configuration setting named `StageCountOnPage.MaxCount` and the value

# Implementation
Code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/StageCountOnPage.cs)
