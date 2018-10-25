# Summary
Checks for a reasonable number of decisions to be made in the actions of a page, if the numbers exceed the configured threshold a warning result is returned, even if there is not business logic in the object is important to try to minimize the number of decisions on a page to improve re-usability and readability

# Configuration
To override the default number of decisions in the rule, you need to include the configuration setting `NoBusinessLogicInObject.MaxCount`

# Implementation
Code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/NoBusinessLogicInObject.cs)