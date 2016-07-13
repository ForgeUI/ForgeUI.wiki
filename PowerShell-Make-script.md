````PowerShell
param([String]$name="ForgeUI")

If (Test-Path ForgeUI) {
	Remove-Item -Recurse -Force ForgeUI
}

git clone --recursive https://github.com/ForgeUI/ForgeUI.git

Set-Location ForgeUI

Compress-Archive -Path Forge* -Update -DestinationPath $name".zip"

Copy-Item $name".zip" ..

Set-Location ..

````