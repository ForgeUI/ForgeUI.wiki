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
````lua
F:API_GetModule(strName)
````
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