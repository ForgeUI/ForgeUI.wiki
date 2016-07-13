# Usage
````lua
F:API_RegisterCallback(luaCaller, "strEventName", fnHandler)
````

````lua
F:API_UnRegisterCallback(luaCaller, "strEventName")
````

````lua
F:API_FireEvent("strEventName"[, args, ...])
````

# Events
## PlayerEnteredCombat
* Is triggered when player enters/leaves combat
* Params
 * bInCombat - Indicates if player is in combat