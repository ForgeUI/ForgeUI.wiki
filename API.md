**ForgeUI** uses two types of **API**. Classical API which functions are stored in public table **ForgeLibs** and **ForgeAPI**, which is called automatically from core to ForgeUI addons/modules.

### ForgeLibs

To be able to uses **ForgeUI's API** need to import libraries to your addon/module using those commands:

````lua
local F = _G["ForgeLibs"]["ForgeUI"] -- ForgeUI API
local G = _G["ForgeLibs"]["ForgeGUI"] -- ForgeUI GUI library
````

**F** is table of all general APIs. You can find list all functions here: [link](https://github.com/ForgeUI/ForgeUI/wiki/F-(main-ForgeUI-API-library))

**G** is table of APIs for working with graphical interface. Adding elements to main **ForgeUI** window, reskinning elements of other addons, ...

### ForgeAPI

**ForgeAPI** is list of automatically called functions, which you can use in your addon/module to load settings, populate options in main ForgeUI window, ... Basically, they are all callbacks but you don't need to register them. Just add them to your addon like this:

````lua
function MyAddon:ForgeAPI_Init()
    -- do stuff here
end
````

List of all **ForgeAPI** function and their description: [link](https://github.com/ForgeUI/ForgeUI/wiki/ForgeAPI)