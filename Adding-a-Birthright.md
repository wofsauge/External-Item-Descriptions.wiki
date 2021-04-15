You can add a player specific Birthright description using the following function:

```lua
EID:addBirthright(characterId, description, playerName, language)
```

The arguments `playerName` and `language` are optional.

# Example usage

```lua
local myPlayerID = Isaac.GetPlayerTypeByName("Funny Test character")
EID:addBirthright(myPlayerID, "This is a custom birthright description for my character")
```