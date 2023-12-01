The new online Coop mode does currently not allow you to use it with mods, because those can cause desyncs easily. However, since EID is a visual mod that doesnt alter vanilla gameplay, it is possible to be used in online coop games.

### We do not guarantee that EID in online coop is completely save. Use at own risk!


***


## How to install
1. Download this modified version of EID: 
[EID Online Coop Version_4.63.zip](https://github.com/wofsauge/External-Item-Descriptions/files/13532572/EID.Online.Coop.Version_4.63.zip)

2. Extract the files and put them into the following folder: \Steam\steamapps\common\The Binding of Isaac Rebirth\resources\scripts
3. Confirm the warning that the main.lua file is replaced. _If you dont get the warning, you did something wrong!_
![image](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/64df6755-3287-4e47-a1ec-c58539ed6290)
4. Play the game

## How does it work?
The modified version of EID gets directly 
loaded by the "scripts/main.lua" file, which circumvents the "mods activated" check. Loading mod files wrong in that way can easily crash the game, therefore its discouraged to use this modding method in most circumstances.
Changes that were made to EID where:
- Change mod location to be inside the scripts folder
- changing all file path references to point to new location
- remove all possible functions that might cause desyncs
- Removed MCM support (config needs to be changed manually)
- Put mod load code into the MC_POST_GAME_STARTED callback to delay the loading. otherwise classes like Sprite(), Game() or Font() dont exist, which causes a crash






