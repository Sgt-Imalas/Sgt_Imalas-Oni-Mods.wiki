# It crashes - what now?
First make sure that your mod is up to date.

Since the games' updating system is beyond buggy, it is mandatory to have [Mod Updater](https://steamcommunity.com/workshop/filedetails/?id=2018291283) installed. The so called "mod manager by ony" is not a valid replacement, as it contains several bugs that amplify the updating systems' issues.

Then use the "Force Update" button on the mod in the mods screen and let mod updater handle the update.

If that does not work, make sure it's not one of the following issues:

## Element mods (Ronivan's Legacy or Rocketry Expanded)
Since the game's update to Unity6, Elemental mods have become incompatible with specific system configurations.

If you are on Linux with Proton and can't get the mod to load - turn off Proton, your distro has become incompatible with element mods under proton (not all distros are affected, it does affect SteamDeck, does not affect Kubuntu)

If you are on Windows, enable BottomUp-ASLR. See: https://www.reddit.com/r/RimWorld/comments/1hrnz18/fix_for_hugslib_blackscreen_when_startup/

## Endless restart loop
Sometimes, a mod will seemingly go into a restart loop, requesting a restart each time you boot up the game.

This is caused by either OneDrive, microsoft controlled folder access or simply an extraction error, but most likely the former.
go to the [OneDrive](#onedrive) section on how to fix that.

If you don't have OneDrive (and it's a potential extraction error), restarting the game manually instead of using the auto restarter message can also solve the issue.

## Mod marked as incompatible
A mod marked as suddenly incompatible is the result of an extraction error; the game failed to properly extract the mod zip to the mod folder.
This can be caused by a few things:
* Vanilla bug: the internal mod updating system can sometimes fail at extracting the zip due to internal race conditions. Install mod updater to prevent that.
* Ony Mod Manager: this mod's shoddy coding practices severely amplify the vanilla bug due to having arbitrary installation fail conditions built in for no reason. Uninstall and unsubscribe from this mod and get Mod Updater instead.
* OneDrive: When OneDrive has broken folder permissions, the game will sometimes be able to remove the old mod installation, but fail at extracting the new files to the folder, leaving it empty and thus marked as "incompatible". Go to the [OneDrive](#onedrive) section on how to fix that

## OneDrive
Windows 11 comes with OneDrive pre-enabled. This is very detrimental to the ONI modding experience, since it tends to fuck up folder permissions, preventing other applications from writing files.

In case of ONI, which stores both mods and saves in your documents folder, this can cause your saves getting lost and your mods not updating properly.

Should you have OneDrive, make sure to **disable it for your documents folder** to prevent it from doing that in the future.
Then, to fix the permissions of your existing oni folders, follow the OneDrive guide in the [Klei Troubleshooter](https://support.klei.com/hc/en-us/articles/360029880551-Oxygen-Not-Included-Troubleshooting-Guide).

Unsubscribing & Resubscribing while in the main menu _can_ potentially fix it temporarily for the mod in question too, but it is not a sustainable solution.

# Still crashing after all of that?
Create a crash report in the [Bug Tracker](https://github.com/Sgt-Imalas/Sgt_Imalas-Oni-Mods/issues).
Make sure to include a full log file that includes the crash:

## Sending a Log
The log file is required to determine what part of the mod is crashing.
Always include it in the reserved section of the crash report.

Also make sure that you **don't** have the mod called "Debug Console" installed, as it completely breaks the normal logging of the game, making the log file useless for debugging.
### The log file location:
**Windows:** `C:\Users\%username%\AppData\LocalLow\Klei\Oxygen Not Included\Player.log`   
**Mac:** `~/Library/Logs/Klei/Oxygen Not Included/Player.log`  
**Linux:** `~/.config/unity3d/Klei/Oxygen Not Included/Player.log`  
### How to send it?
- paste it to https://pastebin.com/
- OR attach as file to the github issue report  

**Can I just send the smaller log from the crash screen?**  
No, that is a "strack trace", and the game's best guess of where things went wrong; it is helpful for Klei team, rarely to modders. Please send the complete file.  


