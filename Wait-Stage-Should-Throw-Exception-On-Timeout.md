# Summary
Checks that the wait stage timeout has an exception to thrown, if no exception is found then it is recorded as a rule violation, if an exception is found, the next check is to make sure the exception type is `System Exception` is not a good practice to classify application time outs as `Business Exceptions` or any other type of exception for that matter

# Configuration
No configuration values are available

# Implementation
Code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/WaitShouldThrowExceptionOnTimeout.cs)