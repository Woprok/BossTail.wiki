# User Interface
The UI is the first point of interaction between the player and the game. It should be intuitive, responsive, and align with the overall visual style of the project.

### Goals
The UI does not aim to reinvent the wheel.  
Instead, it follows established conventions to ensure the experience is smooth and familiar for players.  

### Visuals
The UI color scheme is consistent with the main character design.  

- Primary colors: Green and White  
- Secondary colors: Gray, Black, Red, Blue  

These colors are used across all screens to reinforce the visual identity of the game.  

## Screens

### Menu
![image](https://github.com/user-attachments/assets/1a97fca2-5b4d-4a4a-b105-47daea652785)
- Initial screen when the game starts
- Allows navigation to key areas:
   - Play → Level Selection
   - Settings → Customize controls and preferences
- Features the Mouseketeer in the background to establish the main character visually

### Level
![image](https://github.com/user-attachments/assets/9d4b5275-5424-4290-b2ec-a0443b84f62a)
- Each level is represented by a button
- Tooltips with Level description are shown when hovering over a level button
- Player can return to the main menu

### Settings
![image](https://github.com/user-attachments/assets/d50337bf-1404-4fa0-b854-e53f01d403f2)
![image](https://github.com/user-attachments/assets/61b5dc28-b8c3-4c74-b2a0-2b680fa6245c)
- Lets the player customize:
   - Fullscreen toggle
   - Audio volume
   - Mouse sensitivity
   - Keybindings
- Keybinds also update in-game prompts (e.g., tutorial text or UI hints)
- Back – Return to the menu without saving
- Save – Apply and save changes
- Reset – Revert all settings to default and save

### Credits
![image](https://github.com/user-attachments/assets/53a2ccc5-dcab-474e-a64a-a05e7bd98885)
- Lists all contributors to the project
- Back – Return to the main menu

### Pause
![image](https://github.com/user-attachments/assets/e5fcf981-ef55-4a28-b7c3-ff7c966b9a97)
- Triggered via pause key or when the game window loses focus
- Resume – Continue the current level
- Menu – Exit to the main menu

### Victory
![image](https://github.com/user-attachments/assets/a91fdbfe-124a-4218-aa2e-4407ed8d987c)
- Shown on player successfully finishing the level
- Continue - moves player to next level, if there is any
- Restart - replay the level
- Menu - return to main menu

### Defeat
![image](https://github.com/user-attachments/assets/2bdc7ce3-9d0e-4bbd-9ea8-f7d21c0d57f2)
- Displayed upon player failure
- Restart – Try the level again
- Menu – Return to the main menu


## Ideas & Refinements

### Mouseketeer Interaction in Menu
- The Mouseketeer should react to the mouse or selected button (e.g., turning to face it)
- The character should perform a stabbing animation when a button is pressed

### Victory and Defeat Screen
- Add performance statistics:
   - Time taken
   - Damage dealt/received
   - Score or rank
   - Optional achievement progress

### Settings Screen
- Consider adding:
   - Graphical presets (Low / Medium / High)
   - Controller support options 
   - Anything else common in other games. (e.g. invert camera controls)
