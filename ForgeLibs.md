# Core functions
````lua
F:API_NewAddon(tAddon, tParams)
````
* tAddon - addon table with required variables (_NAME, _API_VERSION & _VERSION)

````lua
F:API_NewModule(tModule, tParams)
````
* tModule - module table with required variables (_NAME, _API_VERSION & _VERSION)

````lua
F:API_GetAddon(strName)
````
* strName - name of the addon
* returns addon registered into ForgeUI. same functionality as Apollo.GetAddon(strName)

````lua
F:API_GetModule(strName)
````
* strName - name of the module
* returns module registered into ForgeUI unless its private

````lua
F:API_GetNamespace(strName)
````
* Returns namespace from main database
* strName - same as addon/module name

````lua
F:API_RegisterNamespaceDefaults(o, tDefaults)
````
* Register/overrides defaults of namespace in main database
* o - instance of addon/module. this determine namespace
* tDefaults - table of default settings. usually called 'tSettings'

````lua
F:API_GetStratum(strName)
````
* strName - "World", "HudLow", "Hud" or "HudHigh"
* used as a parent window for all window elements which has mover associated with them

````lua
F:API_GetStrata()
````
* returns list of all ForgeUI stratum names