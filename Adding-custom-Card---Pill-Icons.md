# Adding Card Front Icons ![card1](https://user-images.githubusercontent.com/245725/100550418-21d5f100-327a-11eb-8d66-e87b051ccfa5.png)
To add card front icons, a new Icon object needs to be added, which has the same ID as your card. 

Its advised that the Animation or frame of the referenced Sprite is at Scale:  `XScale="50" YScale="50"` . This allows for better quality and less space requirement.

Example:
```lua
local mySprite = Sprite()
mySprite:Load("gfx/eid_inline_icons.anm2", true)
local myCardID = Isaac.GetCardIdByName ("My new Card")
EID:addIcon("Card"..myCardID, "myNewCard", -1, 9, 9, -1, 0, mySprite)
```
# Adding Pillcolor Icons ![pill1](https://user-images.githubusercontent.com/245725/100550419-226e8780-327a-11eb-96b5-82c4c21beee1.png)
_**Pill colors are unrelated to actual Pill effects. As long as you dont add new Pillcolors, you dont need to do this!**_

The same prerequirements for cards are needed to add new Pillcolors, too.

Example:
```lua
local mySprite = Sprite()
mySprite:Load("gfx/eid_inline_icons.anm2", true)
local myNewPillColorSubType = 14  -- put your Subtype here
EID:addIcon("Pill"..myNewPillColorSubType , "myNewPillcolor", -1, 9, 9, -1, 0, mySprite)
```


