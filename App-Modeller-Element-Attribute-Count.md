# Summary
Checks in the object application modeler for the number of attributes being used to map the elements. Good practice dictates that a small number of attributes are used to prevent the dynamic nature of the target applications from preventing Blue Prism to find the required element

# Configuration
By default the max number of attributes as configured as 5, you can override this behavior by creating a new application configuration setting named `AppModellerElementAttrCount.MaxCount` and the value

# Implementation
Code can be found [here](https://github.com/marinoscar/rpa-navigator/blob/master/code/luval.rpa.rules/AppModellerElementAttrCount.cs)