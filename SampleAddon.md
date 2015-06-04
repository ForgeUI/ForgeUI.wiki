````lua
----------------------------------------------------------------------------------------------
-- Client Lua Script for ForgeUI addon
--
-- name: 		ForgeUI_SampleAddon.lua
-- author:		Winty Badass@Jabbit
-- about:		Sample addon for ForgeUI
-----------------------------------------------------------------------------------------------

require "Window"

local F = _G["ForgeLibs"]["ForgeUI"] -- ForgeUI API
local G = _G["ForgeLibs"]["ForgeGUI"] -- ForgeGUI

-----------------------------------------------------------------------------------------------
-- ForgeUI Addon Definition
-----------------------------------------------------------------------------------------------
local ForgeUI_SampleAddon = {
	_NAME = "ForgeUI_SampleAddon", -- name of your addon. Should be same as AddonName in toc.xml
	_API_VERSION = 3, -- aPI version. This helps ForgeUI distinguishe outdated addons if ForgeUI's API changes
	_VERSION = "1.0", -- version of your addon. Not much important
	_DB = {}, -- database with all settings for your addon. Is handled by ForgeUI. Doesn't need to be defined here
	DISPLAY_NAME = "Sample addon", -- name of your addon to display. Optional

	tSettings = { -- defaults of your addon. do NOT change these. For work with settings use _DB variable
		profile = { -- those variables will be bind to current profile. global
			bTest = false,
		},
		global = { -- global variables. same for all characters. doesn't change with profile
			crGlobal = "FFCCCCCC"
		},
		char = { -- character's variables. doesn't change with profile
			crChar = "FF333333"
		}
	}
}
-----------------------------------------------------------------------------------------------
-- ForgeAPI
-----------------------------------------------------------------------------------------------
function ForgeUI_SampleAddon:ForgeAPI_Init() -- instead of OnLoad
	Print("ForgeAPI_Init")

	self.xmlDoc = XmlDoc.CreateFromFile("..//ForgeUI_SampleAddon//ForgeUI_SampleAddon.xml")
	self.xmlDoc:RegisterCallback("OnDocLoaded", self)

	F:API_AddMenuItem(self, "Sample item", "AddonWideUniqueKey") -- add item to main ForgeUI window
end

function ForgeUI_SampleAddon:ForgeAPI_LoadSettings() -- load settings here
	Print("ForgeAPI_LoadSettings")

	Print("Profile variable: " .. tostring(self._DB.profile.bTest))
end

function ForgeUI_SampleAddon:ForgeAPI_PopulateOptions()
	Print("ForgeAPI_PopulateOptions")

	local wndGeneral = self.tOptionHolders["AddonWideUniqueKey"] -- this returns window where you can put ui elements

	G:API_AddCheckBox(self, wndGeneral, "Test", self._DB.profile, "bTest", { tMove = {0, 30},
		fnCallback = self.ForgeAPI_LoadSettings })
	G:API_AddColorBox(self, wndGeneral, "Global", self._DB.global, "crGlobal", {
	 	fnCallback = function(...) Print("callback returned this color: " .. arg[2]) end })
end

-----------------------------------------------------------------------------------------------
-- Addon functions
-----------------------------------------------------------------------------------------------
function ForgeUI_SampleAddon:OnDocLoaded() -- classical OnDocLoaded function
	if self.xmlDoc == nil and not self.xmlDoc:IsLoaded() then return end

	Print("OnDocLoaded")
end

-----------------------------------------------------------------------------------------------
-- ForgeUI addon registration
-----------------------------------------------------------------------------------------------
F:API_NewAddon(ForgeUI_SampleAddon) -- register your addon at the end of the lua script
````

[SampleAddon download](https://drive.google.com/open?id=0B2xgwIDVwqcUbjVQMVZxMW1nUjg&authuser=0)