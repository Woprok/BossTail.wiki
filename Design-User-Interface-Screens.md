# User Interface
UI represents first point of interaction between the player and game.  

### Goals
UI does not need to reinvent the wheel. We want simple UI that players are expecting.  

### Visuals
Color scheme for the UI follows the character design. As seen on all screens, the main colors are Green and White. Supplementary colors are Gray, Black, Red and Blue.

## Screens

### Menu
![image](https://github.com/user-attachments/assets/1a97fca2-5b4d-4a4a-b105-47daea652785)
- Initial screen
- Allows player to navigate to most important screens Play -> Level Selection and Settings -> Configuring / Customizing controls
- Menu has Mouseketeer in the background, to immediately show the main character of the game.

### Level
![image](https://github.com/user-attachments/assets/9d4b5275-5424-4290-b2ec-a0443b84f62a)
- Each level is a button
- All levels have tooltip on hover
- Player can return back to Menu

### Settings
![image](https://github.com/user-attachments/assets/d50337bf-1404-4fa0-b854-e53f01d403f2)
![image](https://github.com/user-attachments/assets/61b5dc28-b8c3-4c74-b2a0-2b680fa6245c)
- Allows player to customize experience: Full Screen, Audio Volume, Mouse Sensitivity and Keybinds
- Keybinds allow player to change controls, these control changes are then required to be propagated to the game, including input prompts.
- Back - returns to menu without saving changes
- Save - saves changes
- Reset - resets all values to default and saves them

### Credits
![image](https://github.com/user-attachments/assets/53a2ccc5-dcab-474e-a64a-a05e7bd98885)
- Shows all people that contributed to the project
- Back - returns to the menu

### Pause
![image](https://github.com/user-attachments/assets/e5fcf981-ef55-4a28-b7c3-ff7c966b9a97)
- Ingame pause screen invoked by a pause keybind or game loosing focus
- Resume - continue playing from the moment of the pause
- Menu - leave the current level and return to main menu

### Victory
![image](https://github.com/user-attachments/assets/a91fdbfe-124a-4218-aa2e-4407ed8d987c)
- Shown on player successfully finishing the level
- Continue - moves player to next level, if there is any
- Restart - replay the level
- Menu - return to main menu

### Defeat
![image](https://github.com/user-attachments/assets/2bdc7ce3-9d0e-4bbd-9ea8-f7d21c0d57f2)
- Restart - replay the level
- Menu - return to main menu

## Ideas & Refinements

### Mouseketeer and UI
In the Menu: 
- Mouseketeer should followed the mouse cursor or the focused UI element
- Mouseketeer should "stab" the button

### Victory and Defeat Screen
- Show additional data, e.g. damage dealt / taken, time to finish, score, achievements

### Settings Screen
- Include additional options and graphical presets.