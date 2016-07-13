# Usage
````lua
F:API_RegisterEvent(luaCaller, "strEventName", handler[, arg])
````
* Handler can be both function or name of the method in luaCaller.
* If arg is present, it will be received as first argument in handler cuntion.

````lua
F:API_UnregisterEvent(luaCaller, "strEventName")
````

````lua
F:API_SendEvent("strEventName"[, args, ...])
````

# Events
## PlayerEnteredCombat
* Is triggered when player enters/leaves combat
* Params
 * bInCombat - Indicates if player is in combat