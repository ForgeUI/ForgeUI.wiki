# ForgeUI make script
Usage: `.\Make_ForgeUI.ps1 -v {version}`

````PowerShell
param([String]$name="ForgeUI", [String]$v="")

If (Test-Path ForgeUI) {
	Remove-Item -Recurse -Force ForgeUI
}

git clone --recursive https://github.com/ForgeUI/ForgeUI.git

Set-Location ForgeUI

Compress-Archive -Path Forge* -Update -DestinationPath $name" v"$v".zip"

Copy-Item $name" v"$v".zip" ..

Set-Location ..

````

# ForgeUI_ActionBarsExt make script
Usage: `.\Make_ForgeUI_ActionBarsExt.ps1 -v {version}`

````PowerShell
param([String]$name="ForgeUI_ActionBarsExt", [String]$v="")

If (Test-Path ForgeUI_ActionBarsExt) {
	Remove-Item -Recurse -Force ForgeUI_ActionBarsExt
}

git clone --recursive https://github.com/ForgeUI/ForgeUI_ActionBarsExt.git

Set-Location ForgeUI_ActionBarsExt

New-Item -ItemType Directory -Path ForgeUI_ActionBarsExt

Copy-Item ForgeUI_ActionBarsExt.lua ForgeUI_ActionBarsExt
Copy-Item toc.xml ForgeUI_ActionBarsExt

Compress-Archive -Path ForgeUI_ActionBarsExt -Update -DestinationPath $name" v"$v".zip"

Copy-Item $name" v"$v".zip" ..

Set-Location ..

````