````lua
function MyAddon:ForgeAPI_Init()
````

**Init** is called after **ForgeUI's core** has been fully initialized. Replaces **OnLoad**

````lua
function MyAddon:ForgeAPI_PreInit()
````

**PreInit** is called right after **MyAddon** requests for registration and all requirements all met (right **_API_VERSION** and unique **_NAME**). Can be used for registration of event handlers that has to be registered as soon as possible (UnitCreated)

````lua
function MyAddon:ForgeAPI_LoadSettings()
````

**LoadSettings** is called when main database is loaded and everytime profile is changed/deleted. This function is used for loading your default settings. Can be used like a callback when settings of MyAddon is changed.

````lua
function MyAddon:ForgeAPI_PopulateOptions()
````

**PopulateOptions** is really similar to **LoadSettings**. Is called at same moments, but is not recommended to be called by **MyAddon**. Is used to populate options in main **ForgeUI** window, with help of **ForgeGUI** library.