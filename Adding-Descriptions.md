Descriptions are the core feature of EID. They describe the effect of the item in a short, precise and easy to understand way.

# Loading order
Item descriptions can be defined in multiple ways. EID always tries to load the descriptions in a specific order to ensure the maximum "accuracy" of a description given the installed mods.

**The mod always tries to load the current Language first**. If it cant find anything, it tries to find something in the English translation.

The order is as follows:

`1. Info added using functions` > `2. Infos added using Legacy method` > `3. Infos from EID language pack files` > `4. Infos taken from the Game's XML files`

# Adding descriptions
EID-Descriptions can be added to any item or entity of the game. To do this, the EID API provides the following functions:
```lua
-- For Collectibles.     Optional parameters: itemName, language
EID:addCollectible(id, description, itemName, language)

-- For Trinkets.         Optional parameters: itemName, language
EID:addTrinket(id, description, itemName, language)

-- For cards/runes.      Optional parameters: itemName, language
EID:addCard(id, description, itemName, language)

-- For pilleffect ids.   Optional parameters: itemName, language
EID:addPill(id, description, itemName, language)
```
* **id** is refering to the specific subType of the entity.
* **description** is a string containing the itemdescription. See more on that [>>> further down <<<](https://github.com/wofsauge/External-Item-Descriptions/wiki/How-to-add-descriptions#descriptions-and-formatting)
* **itemName** (Optional) Can be used to define a custom name. If not set, the mod takes the name from the ingame ItemConfig (XML-files)
* **language** (Optional) Can be used to add the description into a specific language-pack. Default is `en_us`(english) 
    * List of available translations: [Translations](https://github.com/wofsauge/External-Item-Descriptions/wiki/Translations)


## **Examples**
* `EID:addCollectible(1, "Some text")` -- Overrides the description for "Sad Onion" ![collectibles_001_thesadonion](https://user-images.githubusercontent.com/245725/98411483-6bb22980-2076-11eb-8cf0-944d8ff5d2b3.png)
* `EID:addCollectible(1, "Some text", "New name")` -- Overrides the description for "Sad Onion" and renames it into "New name" ![collectibles_001_thesadonion](https://user-images.githubusercontent.com/245725/98411483-6bb22980-2076-11eb-8cf0-944d8ff5d2b3.png)
*  Seting a russian translation for a custom item:
```lua
local myItemId = Isaac.GetItemIdByName("My Item Name");
EID:addCollectible(myItemId, "водка лучше пива", "Блядь", "ru")
```
## Adding Transformations
See here: [>>> How to add Transformations <<<](https://github.com/wofsauge/External-Item-Descriptions/wiki/Adding-Transformations)

## Adding descriptions to any entity
In addition to adding descriptions to items, it is also possible to add descriptions to any entity of the game. this can be achieved with the following function:
```lua
-- For any entity.       Optional parameters: language
EID:addEntity(id, variant, subtype, entityName, description, language)
```
* **id**, **variant** and **subtype** define the specific entity. When subtype is -1 or empty, it will affect all subtypes of that entity.
* **entityName** will be the text that is displayed in the "name" field of the description
* **description** is the description of the entity
* **language** (Optional) Can be used to add the description into a specific language-pack

# Descriptions and Formatting
Descriptions are defined using a single string.


## New Lines
**New lines are added with the # Character.**

Every new line starts with a bulletpoint indicator or an icon. 

Example:
`"Test description#A second line#A third line"`

![](https://user-images.githubusercontent.com/245725/98402052-ee32ed00-2066-11eb-9700-2323c4b33d32.png)
## **Editing Bulletpoints**.
The bulletpoints infront of each line can be replaced with inline Markup Icons. The mod will try to read a markup string in the first position of a new line. 

**The markup needs to be followed by a space!**

**Example**:

_Description_:`"Some text#↑ Some text#↓Some text#{{Heart}} Some text#{{Blank}}#{{Blank}} Some text"`

![bulletpoints](https://user-images.githubusercontent.com/245725/98714056-b8547800-2388-11eb-90e3-7d92423783e1.png)

_Explanation of the lines_:

1. `Default bulletpoint` -- Line doesnt start with something special. **Normal bulletpoint** will be rendered
2. `↑ space after icon` -- Line starts with markup. Use **Markup icon as bulletpoint** icon
3. `↓no space after icon` -- No space after icon will render the **icon at the start of the text**, rather than as a bulletpoint
4. `{{Heart}} a custom icon as bulletpoint` -- Same as 2. but with an explicit icon markup definition
5. `{{Blank}}` -- (a Line with only a {{Blank}} in it) Renders an **empty line** without bulletpoint or text. Good for spacing things
6. `{{Blank}} A line without a bulletpoint` -- Renders the text **without any bulletpoint**


## **Markup and inline icons**
Every text rendered with EID does support the usage of the custom "Markup" of the mod. This allows mods to render icons and colored text inside their descriptions and objectnames.
#### [>>> More about Markup <<<](https://github.com/wofsauge/External-Item-Descriptions/wiki/Markup)