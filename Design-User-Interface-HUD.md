# In-Game UI

### Goals
- Minimalistic
- Show all important informations
- do not distract player from the boss

## Screens

### HUD
![image](https://github.com/user-attachments/assets/cb2bbd64-381b-41ef-86a3-95a8d4b06f16)
- Common HUD
- Shows only core elements:
   - Boss Health Bar
   - Player Health Bar
   - Player Action Bar   
  
  
![image](https://github.com/user-attachments/assets/56a1ade1-5c3f-40d7-9edc-ade802b8875c)
- Tutorial HUD, extends the Common HUD
- Contains Tutorial Hints
  
#### Boss Health Bar
![image](https://github.com/user-attachments/assets/44501801-727d-4649-a03e-2b07afccbb4c)  
- Shows boss current HP
- Animated on damage taken
#### Player Health Bar
![image](https://github.com/user-attachments/assets/19d282eb-5333-4eed-aa7c-36f73f872e9f)  
- Shows player current HP
- Animated on damage taken
#### Player Action Bar
![image](https://github.com/user-attachments/assets/888f62f5-ed85-477b-8537-d66c18eb971e)  
- Shows all player actions: Melee Attack, Ranged Attack, Dash, Jump
- Visual indicators:
   - Green - available
   - Red - cooldown
- Jump works as progress bar, showing the jump height
#### Tutorial Hints
![image](https://github.com/user-attachments/assets/989a2603-c3b2-4a91-8638-fce8d88d93c9)  
- Shows current tutorial data
   - Tip Goal  
   - Tip Flavor
   - Tip Title
   - Tip Description
- Tip Description supports Input Prompts, showing current keybinds 

### None
![image](https://github.com/user-attachments/assets/ab7563fc-c9f7-487e-9a7b-75afd2a102e3)
- Cinematic HUD, that has no UI elements