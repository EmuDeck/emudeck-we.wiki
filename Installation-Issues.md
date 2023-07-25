# I can't get a token
Try getting it from https://token.emudeck.com

# Windows says EmuDeck has the Wacatac.B!ml virus
It's a false positive from Windows Defender, you can ignore it safely.

# Windows can't open the EmuDeck installer, it wants to open it using the Windows Store.
Right click on the .exe -> Properties -> uncheck the Blocked checkbox

# Edge says EmuDeck is not a known file and that might be dangerous
Download it using other browser. ( We are working on a fix )

# EmuDeck won't go any further than the "checking for updates message"
Open CMD and run powershell. If it gives you an error you have to follow this instructions: https://confluence.atlassian.com/bamkb/powershell-is-not-recognized-as-an-internal-or-external-command-1095246216.html#:~:text=This%20is%20caused%20by%20the,%5CSystem32%5CWindowsPowerShell%5Cv1

Try changing your DNS using this tutorial: https://pureinfotech.com/change-dns-server-address-windows-11/#:~:text=To%20change%20the%20DNS%20address,and%20change%20the%20DNS%20address.

If it doesn't give you an error then delete this folder: USERFOLDER/AppData/Roaming/EmuDeck/backend and launch EmuDeck again.


# EmuDeck won't allow me to select any Drive
Open CMD and run powershell. If it gives you an error you have to follow this instructions: https://confluence.atlassian.com/bamkb/powershell-is-not-recognized-as-an-internal-or-external-command-1095246216.html#:~:text=This%20is%20caused%20by%20the,%5CSystem32%5CWindowsPowerShell%5Cv1


# 7zip and git are not being installed

You need to have your Program Files directory on your C drive, if you don’t please wait until we update EmuDeck to be able to use 7zip from other drives.

If you have it on your C drive, open Powershell and paste these commands:

winget install -e --id Git.Git --accept-package-agreements --accept-source-agreements

winget install -e --id 7zip.7zip --accept-package-agreements --accept-source-agreements

