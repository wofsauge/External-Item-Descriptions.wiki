All transformations are defined by a unique identifier and a list of displaynames.

The vanilla transformation-identifiers are listed in a seperate enum: `EID.TRANSFORMATION`

## Adding a new Transformation

```lua
-- Create Transformation object
-- Format: UniqueName, Displayname, Language (default:"en_us")
EID:createTransformation("NewTransform1", "New transformation")
-- Add russian display name to created Transformation
EID:createTransformation("NewTransform1", "New russian transformation", "ru")

-- Assign Transformation to My Reflection
EID:assignTransformation("collectible", 5, "NewTransform1")
```
**!Note:** `EID:AssignTransformation()` does add to existing transformations!

![unknown](https://user-images.githubusercontent.com/245725/99461310-e2caa600-2931-11eb-8e9a-0c52dfabbad0.png)

## Adding multiple Transformations
Its possible to assign as many transformations to an entity as you wish. To accomplish this, seperate the transformation identifiers using a Comma `,`
```lua
EID:assignTransformation("collectible", 5, EID.TRANSFORMATION["GUPPY"]..",NewTransform1,"..EID.TRANSFORMATION["MUSHROOM"])
-- OR use the ids directly
EID:assignTransformation("collectible", 5, "1,NewTransform1,2")
```

![multi Transforms](https://user-images.githubusercontent.com/245725/99463264-a7ca7180-2935-11eb-8f90-b0d4ae790484.png)

## Removing Transformations
Its also possible to remove/unassign as many transformations of an entity as you wish. For that you can use the following function:
```lua
EID:removeTransformation(targetType, targetIdentifier, transformationString)
-- Example
EID:removeTransformation("collectible", 5, "1") -- Removes transformation "GUPPY" from My Reflection
```
## Adding Transformation icon
The icon of each Transformation is determined by the transformations unique Identifier. 

**If no icon is found**, it will use the default transformation icon ![default transformation](https://user-images.githubusercontent.com/245725/98424410-f05e7100-2091-11eb-8a6c-c86e628d84f9.png)

To add an icon to a transformation, you need to create a new icon with the same unique identifier as your transformation.
```lua
local dummySprite = Sprite()
dummySprite:Load("gfx/eid_inline_icons.anm2", true)
-- Add icon with the same Identifier as the transformation (NewTransform1)
EID:addIcon("NewTransform1", "hearts", 2, 9, 9, -1, 0, dummySprite)

-- The icon will now be assigned to this transformation entry:
EID:createTransformation("NewTransform1", "New transformation")
```
![custom icon](https://user-images.githubusercontent.com/245725/99463372-e102e180-2935-11eb-90d1-7d79f52577e1.png)

## Change the number of required items for a transformation
You can define the number of required items for a transformation, by adding an entry of your transformation in the "EID.TransformationData" table.

Example:
```lua
local transformationID = "MyCoolTransformation"
EID:createTransformation(transformationID , "Cool Transformation")
EID.TransformationData[transformationID] = {NumNeeded = 5}

-- for testing purposes, we add "Sad Onion" to our transformation item pool
EID:assignTransformation("collectible", 1,  transformationID) 
```
<img width="353" height="101" alt="grafik" src="https://github.com/user-attachments/assets/03748958-d82a-4449-8732-9564e1f9f39f" />
