# Build  

You can find the latest [export config](https://github.com/Woprok/BossTail/blob/master/export_presets.cfg) in the repository.
There are two presets: one for **debug** and one for **release**.   

During export, you may encounter some errors. In most cases, these are harmless warnings caused by missing tools.  
To avoid them, make sure you have the correct editor configuration in Godot.  
You can suppress these warnings by setting up both [signtool](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool) and [rcedit](https://github.com/electron/rcedit/releases) in `Godot->Editor->Editor Settings->Export->Windows`.  
Both fields require only the path to the executable of the respective tool.  
 
# Creating Release   
1. Update the version in `Godot->Project->Project Settings->Version`    
2. Set `GlobalInstance.gd->enable_debug` to `false`  
3. Export the **Release** version
   - (Release Only) When choosing the export location, uncheck the option “Export With Debug”. If checked the title of the game will contain '(DEBUG)'.     
4. Upload to [GitHub Releases](https://github.com/Woprok/BossTail/releases). 
5. Set correct version tag in the repository.  
6. (Release Only) Upload to [itch.io page](https://woprok.itch.io/mouseketeer)

# Running a Build  

Based on the latest project and export configuration, all local data is stored at:
`C:\Users\USER_NAME\AppData\Roaming\Mouseketeer`  
This folder contains saved user data and logs, which can be useful for debugging issues.

## Logs
Logs are also mentioned as part of the [user documentation](https://github.com/Woprok/BossTail/wiki/User-Documentation#logs)
