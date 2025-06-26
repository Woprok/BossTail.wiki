# Build  

You can find latest [export config](https://github.com/Woprok/BossTail/blob/master/export_presets.cfg) in repository.
There are 2 configs, one for debug and one for release.   

During the export you might encounter errors, in that case verify that you have correct editor config in Godot. They are just noise, so they are not needed. You can address them by setting up both [signtool](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool) and [rcedit](https://github.com/electron/rcedit/releases) in `Godot->Editor->Editor Settings->Export->Windows`. Both require just a path to executable of the tool.  

# Creating Release   
1. Update version in `Godot->Project->Project Settings->Version  `  
2. `GlobalInstance.gd->enable_debug` set to false  
3. Export Release   
4. Upload to Git or/and any relevant site. 
5. Set correct version tag in the repository.  

# How to get rid of DEBUG in name
- When selecting export loccation, uncheck Export with Debug

# Running a Build  

Based on latest project and export configs. All local data should be at:  
`C:\Users\USER_NAME\AppData\Roaming\Mouseketeer`  
Notable you can find saved user data and logs there, which might help with debugging.  
## Logs
Additional info about logs can also be found in [user documentation](https://github.com/Woprok/BossTail/wiki/User-Documentation#logs)
