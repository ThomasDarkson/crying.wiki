Crying Level is a player-specific feature that regulates how active the [Crier](https://github.com/TahirToprakKarabekiroglu/crying/wiki/Crier) effect on a player is. 
If a player is wearing not wearing any Crying armor, this feature is inactive until the player wears any Crying armor.

Amount of crying levels on a player depends on their worn crying armor count. For every one crying armor, their maximum crying level increases by 5. 
For example if a player is wearing full set crying armor, their maximum crying level will be 20.

The crying level is shown with a bar that shows the current level and the max level.
### Player wearing 1 crying armor
![image](https://github.com/user-attachments/assets/67f7423a-5ff9-4fde-bc15-a8149609fe80)

### Player wearing 2 crying armors
![image](https://github.com/user-attachments/assets/cb494e99-6b4a-44e1-aab1-88e9b98a02d2)

### Player wearing 3 crying armors
![image](https://github.com/user-attachments/assets/7e3f7835-83b0-49df-90e0-1091972193a4)

### Player wearing 4 crying armors
![image](https://github.com/user-attachments/assets/6a85e133-e345-49a1-a2f7-e9bf0b1e0f4c)

***

The effectiveness of the Crier effect is calculated with `Crying Level ÷ Max Crying Level`.
Any damage from any hostile mob will drain the levels, draining **1** level every **4** damage taken.

If the level hits zero, the Crier effect will be inactive. Bar will always go into regeneration process after the Crying Level hits zero, and will regenerate to full.

- On **Hard** difficulty, one Crying level regenerates every **16** seconds.
- On **Normal** difficulty, one Crying level regenerates every **8** seconds.
- On **Easy** difficulty, one Crying level regenerates every **4** seconds.
- On **Peaceful** difficulty, one Crying level regenerates every second.

If the player is sprinting, the regeneration process will take one second slower.

The regeneration process will be aborted if the player takes damage from any hostile mob. Fall damage, fire, drowning and freezing doesn't count and therefore will not abort the regeneration process and will not drain any Crying Level. Also any damage from a neutral mob that turned hostile also will not abort the process and won't drain any Crying Level.

Killing a hostile mob will regenerate **1** Crying Level and will restart the regeneration process if it's been aborted.

Drinking water will regenerate **2** Crying Levels instead of 1 and will restart the regeneration process if it's been aborted.

![New project](https://github.com/user-attachments/assets/70086b50-c6ea-434a-811a-275587725863)
