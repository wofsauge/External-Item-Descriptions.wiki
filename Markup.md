EID uses a custom developed markup language to format rendered texts and add inline icons, custom colors and effects.

# Markup usage
#### Example: `{{Heart}}` = ![heart icon](https://user-images.githubusercontent.com/245725/98404176-67800f00-206a-11eb-8141-e6821ebedb6d.png)
All markup objects start with an `{{` indicator, followed by the _name of the markup object_, and finished off with an `}}` indicator.

**!! Markup is Case Sensitive !!**
# Markup shortcuts
Some frequently used markup objects do have shortcut representations to make it easier to write descriptions.

**Shortcuts:**

* `\1` or `↑` = {{ArrowUp}} = Green "positive" arrow icon
* `\2` or `↓` = {{ArrowDown}} = Red "negative" arrow icon
* `\3` or `!!!` = {{Warning}} = Yellow "warning" exclamation icon
* `{{CR}}` = {{ColorReset}} = Color reset (see Color Paragraph)
* `\7` or `\007` = Bulletpoint character (circle)
* `ǂ` = {{Hashtag}} = adds a # Hashtag into the description without causing the start of a new line
* `{{Blank}}` = Invisible Icon 
* `{{IND}}` = {{Indent}} = Indents a bullet point. Multiple indent markups in one line can be used to indent a line multiple times


# Colors
Colors are
#### Example: `{{ColorRed}}` = Colors the following text red
`{{CR}}` or `{{ColorReset}}` = Can be used to reset a color back to the color the line was started with

![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/245725/98403852-e6c11300-2069-11eb-80af-01b9f0395027.gif)

| Markup | {{ColorText}} | {{ColorTransform}} | {{ColorError}} | {{ColorObjName}} | {{ColorReset}} |
| :--: | :--: | :--: | :--: | :--: | :--: |
| Effect | Default text color | Default transformation color | Default error color | Default name color | Used to reset preceeding colors |

| Markup | {{ColorBlack}} | {{ColorWhite}} | {{ColorRed}} | {{ColorLime}} | {{ColorBlue}} |{{ColorYellow}} |{{ColorCyan}} |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Effect | Black | White | Red | Lime | Blue | Yellow | Cyan|

| Markup | {{ColorPink}} | {{ColorSilver}} | {{ColorGray}} | {{ColorMaroon}} | {{ColorOlive}} |{{ColorGreen}} |{{ColorPurple}} |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Effect | Pink | Silver| Gray| Maroon | Olive| Green | Purple|

| Markup | {{ColorTeal}} | {{ColorNavy}} | {{ColorOrange}} | {{ColorPastelBlue}} | {{ColorLavender}} | {{ColorLightOrange}} | {{ColorLightYellow}} |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Effect | Teal| Navy | Orange | Pastel Blue | Lavender | Light Orange | Light Yellow | 

#### Special Colors
The following colors are animated text effects. **Blink** and **Fade** can also be colored as seen in the example aboth, since they act as a secondary effect. They can therefore the combined with other colors or effects.
| Markup | {{ColorRainbow}} | {{ColorBlink}} | {{ColorFade}} | {{ColorGold}} | {{BlinkYellowGreen}} | {{BlinkYellowRed}} | {{BlinkGray}} | {{BlinkPink}} | {{BlinkBlue}} | {{BlinkGreen}} | {{ColorShinyPurple}} | {{BlinkBirthright}} |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Effect | Rainbow effect| Text blinks in an interval | Texts fades in and out | Gold rainbow color effect | Yellow to greenfor positivecar battery effects | Yellow to red for negative car battery effects | Silver to gray, for Black Feather? | Pink for BFFs <3 | Blue for Hive Mind | Subtle green glow | Shiny purple color effect | Blink between the two shades of tan on Birthright | 


# Icons

#### Important Icons
| Markup | {{ERROR}} | {{ArrowUp}} | {{ArrowDown}} | {{Warning}} | {{Blank}} |
| :--: | :--: | :--: | :--: | :--: | :--: |
| **Icon** | ![icon_3_0](https://user-images.githubusercontent.com/245725/98407993-d5c7d000-2070-11eb-80aa-15ba6bdd93e4.png) | ![icon_3_1](https://user-images.githubusercontent.com/245725/98407994-d6606680-2070-11eb-82db-e6878d63156d.png) | ![icon_3_2](https://user-images.githubusercontent.com/245725/98407995-d6606680-2070-11eb-9659-08531d89bb6a.png) |![icon_3_3](https://user-images.githubusercontent.com/245725/98407996-d6606680-2070-11eb-8a10-f97398e2d1e4.png) | (No icon) |

#### Dynamic Icons
Its possible to render specific item icons as well, using the following markup and **replacing the `[ITEMID]`** with the desired id of the item to render. 

**Modded items work,** too, but make sure to use the an dynamic itemid definition like this:  
```
local itemId = Isaac.GetItemIdByName("My Item")
local myDescription = "Some text with my item icon {{Collectible"..itemId .."}}"
```

**Example**: `{{Collectible1}}` will render the "Sad Onion"![collectibles_001_thesadonion](https://user-images.githubusercontent.com/245725/98411483-6bb22980-2076-11eb-8cf0-944d8ff5d2b3.png) as an icon
| Markup | {{Collectible}} | {{Collectible[ITEMID]}} | {{Trinket}} | {{Trinket[ITEMID]}} | {{GoldenTrinket[ITEMID]}} | {{Card[ITEMID]}}| {{Pill[ITEMID]}}|
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| **Icon** | ![icon_6_2](https://user-images.githubusercontent.com/245725/98408026-dc564780-2070-11eb-8c89-56f0b50d25ae.png) | ![collectibles_001_thesadonion](https://user-images.githubusercontent.com/245725/98411483-6bb22980-2076-11eb-8cf0-944d8ff5d2b3.png) | ![icon_6_4](https://user-images.githubusercontent.com/245725/98408029-dceede00-2070-11eb-827a-a66e39d02b52.png) |![trinket_001_swallowedpenny](https://user-images.githubusercontent.com/245725/98411517-78368200-2076-11eb-8f6b-e67b6efb048b.png) | Trinket icon with golden animation |![card1](https://user-images.githubusercontent.com/245725/100550418-21d5f100-327a-11eb-8d66-e87b051ccfa5.png) (*)|![pill1](https://user-images.githubusercontent.com/245725/100550419-226e8780-327a-11eb-96b5-82c4c21beee1.png) (*)|

 (*) Cardfront and Pillcolor Sprites are not dynamic. New ones need to be added manually. See this Tutorial for help:  [Adding Pillcolors and Cardfront sprites](https://github.com/wofsauge/External-Item-Descriptions/wiki/Adding-Pill-colors-and-Card-front-icons)

**Icon Backgrounds**

Its possible to add background images into dynamic icons, by adding an entry to the `EID.MarkupBackgroundKeywords` table.
Right now, we support "Book of Virtues" as a background image with the keyword `Virtues`.

To add a background to an icon, simply add the keyword from the table in front of the markup name. 

**Example**: `{{VirtuesCollectible655}}` = <img width="53" height="38" alt="grafik" src="https://github.com/user-attachments/assets/f3ff24b6-4e5b-45ae-ba55-862953a7a950" />


**CardIDs:**

![cardIDs](https://user-images.githubusercontent.com/245725/100550747-4337dc80-327c-11eb-8ab6-7c61ff11d4f4.png)

**PillIDs:**

![pillIDs](https://user-images.githubusercontent.com/245725/100550797-b04b7200-327c-11eb-84f2-0a11e14933e7.png)

#### Numbers
| Markup | {{0}} | {{1}} | {{2}} | {{3}} | {{4}} | {{5}} | {{6}} | {{7}} | {{8}} | {{9}} | {{10}} | {{11}} | {{12}} |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| **Icon** | ![numbers_0_0](https://user-images.githubusercontent.com/245725/98407924-c183d300-2070-11eb-8c06-53882a505f1e.png) |![numbers_0_1](https://user-images.githubusercontent.com/245725/98407925-c21c6980-2070-11eb-9727-c236f5fd834b.png) |![numbers_0_2](https://user-images.githubusercontent.com/245725/98407927-c21c6980-2070-11eb-99c8-4517b1688f0a.png) |![numbers_0_3](https://user-images.githubusercontent.com/245725/98407929-c2b50000-2070-11eb-86b3-b88589ae09af.png) |![numbers_0_4](https://user-images.githubusercontent.com/245725/98407930-c2b50000-2070-11eb-860d-292f16b9113c.png) |![numbers_0_5](https://user-images.githubusercontent.com/245725/98407933-c34d9680-2070-11eb-89b0-5b2ec611607b.png) |![numbers_0_6](https://user-images.githubusercontent.com/245725/98407934-c34d9680-2070-11eb-85e1-ef03ed05c729.png) |![numbers_0_7](https://user-images.githubusercontent.com/245725/98407936-c34d9680-2070-11eb-857a-8b2b97d81ea4.png) |![numbers_0_8](https://user-images.githubusercontent.com/245725/98407938-c3e62d00-2070-11eb-8c76-a87a700dde9d.png) |![numbers_0_9](https://user-images.githubusercontent.com/245725/98407941-c3e62d00-2070-11eb-8ec1-1aab0b1651b4.png) |![numbers_0_10](https://user-images.githubusercontent.com/245725/98407942-c47ec380-2070-11eb-8e3c-13ed0381e0c5.png) |![numbers_0_11](https://user-images.githubusercontent.com/245725/98407943-c47ec380-2070-11eb-8e51-76919394bc1b.png) |![numbers_0_12](https://user-images.githubusercontent.com/245725/98407944-c47ec380-2070-11eb-92ed-31fa9c46cf7f.png) |

#### Behaviors
| Markup | Icon |
| :--: | :--: |
| {{Throwable}}| ![image](https://user-images.githubusercontent.com/73142552/158037278-e4088e33-d01b-41ae-8f7c-4310740422f5.png) |
| {{Chargeable}}| ![image](https://user-images.githubusercontent.com/73142552/158037290-170aec22-e9bd-44e1-bea2-8d82bb78e67f.png) |

#### Quality
| Markup | Icon |
| :--: | :--: |
| {{Quality0}} | ![image](https://user-images.githubusercontent.com/73142552/158037641-7b6f8dbf-ead5-40bb-95c6-e65a399fe358.png) |
| {{Quality1}} | ![image](https://user-images.githubusercontent.com/73142552/158037654-065d374b-7907-4909-836b-821b472a04f6.png) |
| {{Quality2}} | ![image](https://user-images.githubusercontent.com/73142552/158037662-5d4d8280-89b0-4644-b67f-bb67391f7dfa.png) |
| {{Quality3}} | ![image](https://user-images.githubusercontent.com/73142552/158037685-b5e580a9-4cee-4b23-beba-7c8beb458726.png) |
| {{Quality4}} | ![image](https://user-images.githubusercontent.com/73142552/158037692-422b3b60-7ba5-46a6-bdf8-a3e4e1192520.png) |

#### Hearts
| Markup | Icon |
| :--: | :--: |
| {{Heart}}| ![icon_1_0](https://user-images.githubusercontent.com/245725/98407966-d19bb280-2070-11eb-839b-a42d07675565.png) |
| {{HalfHeart}}| ![icon_1_1](https://user-images.githubusercontent.com/245725/98407969-d2344900-2070-11eb-8073-5215847d4508.png) |
| {{EthernalHeart}}| ![icon_1_2](https://user-images.githubusercontent.com/245725/98407970-d2ccdf80-2070-11eb-8709-9581dbfb106e.png) |
| {{EmptyHeart}}| ![icon_1_3](https://user-images.githubusercontent.com/245725/98407971-d2ccdf80-2070-11eb-9852-7f0c82888481.png) |
| {{BlendedHeart}}| ![icon_1_4](https://user-images.githubusercontent.com/245725/98407973-d2ccdf80-2070-11eb-9980-639f648c523f.png) |
| {{BoneHeart}}| ![icon_1_5](https://user-images.githubusercontent.com/245725/98407974-d3657600-2070-11eb-8c24-2e1a37abcaa5.png) |
| {{HalfBoneHeart}}| ![icon_1_6](https://user-images.githubusercontent.com/245725/98407975-d3657600-2070-11eb-81e6-57378da54d03.png) |
| {{EmptyBoneHeart}}| ![icon_1_7](https://user-images.githubusercontent.com/245725/98407976-d3fe0c80-2070-11eb-879e-093e4bd63ce0.png) |
| {{SoulHeart}}| ![icon_2_0](https://user-images.githubusercontent.com/245725/98407980-d3fe0c80-2070-11eb-9c47-a5e50480ad4a.png) |
| {{HalfSoulHeart}}| ![icon_2_1](https://user-images.githubusercontent.com/245725/98407981-d3fe0c80-2070-11eb-8012-4abee0e2a91c.png) |
| {{BlackHeart}}| ![icon_2_2](https://user-images.githubusercontent.com/245725/98407982-d496a300-2070-11eb-8312-77e9f98ed787.png) |
| {{HalfBlackHeart}}| ![icon_2_3](https://user-images.githubusercontent.com/245725/98407986-d496a300-2070-11eb-833f-087ea423b45c.png) |
| {{GoldenHeart}}| ![icon_2_4](https://user-images.githubusercontent.com/245725/98407988-d52f3980-2070-11eb-8189-2d2d95024dcf.png) |
| {{CoinHeart}}| ![icon_2_5](https://user-images.githubusercontent.com/245725/98407989-d52f3980-2070-11eb-8c5a-32c4260840b9.png) |
| {{HalfCoinHeart}}| ![icon_2_6](https://user-images.githubusercontent.com/245725/98407990-d52f3980-2070-11eb-8057-6ce3f55792da.png) |
| {{EmptyCoinHeart}}| ![icon_2_7](https://user-images.githubusercontent.com/245725/98407992-d5c7d000-2070-11eb-8589-0046bc7e6390.png) |
| {{RottenHeart}} | ![image](https://user-images.githubusercontent.com/73142552/158038278-7e96ad7c-d6ab-465f-a078-0be95f9812dd.png) |
| {{BrokenHeart}} | ![image](https://user-images.githubusercontent.com/73142552/158038302-52acffe0-351e-4403-935f-befc9d5e6464.png) |
| {{RottenBoneHeart}} | ![image](https://user-images.githubusercontent.com/73142552/158038309-c7d525cd-0dc2-4d86-be6d-b34576ced49f.png) |
| {{UnknownHeart}} | ![image](https://user-images.githubusercontent.com/73142552/158038343-b0da1aca-af6c-4af0-a026-48e39075c167.png) |
| {{HolyMantleSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158038322-8b324aeb-552b-4972-9869-683fc55d73bd.png) |
| {{HolyMantle}} | ![image](https://user-images.githubusercontent.com/73142552/158038365-af8c5309-9fb8-46d1-ae57-f378bc87b657.png) |


#### Pickups
| Markup | Icon |
| :--: | :--: |
| {{Key}}| ![icon_4_0](https://user-images.githubusercontent.com/245725/98407997-d6f8fd00-2070-11eb-8a75-0c093c467e17.png) |
| {{GoldenKey}}| ![icon_4_1](https://user-images.githubusercontent.com/245725/98407999-d6f8fd00-2070-11eb-9867-1f8f2edbe81a.png) |
| {{Bomb}}| ![icon_4_2](https://user-images.githubusercontent.com/245725/98408000-d7919380-2070-11eb-9404-a7d56e84ba2b.png) |
| {{GoldenBomb}}| ![icon_4_3](https://user-images.githubusercontent.com/245725/98408001-d7919380-2070-11eb-81a3-eced15589347.png) |
| {{Coin}}| ![icon_4_4](https://user-images.githubusercontent.com/245725/98408002-d7919380-2070-11eb-8a5a-fd5741a6eeb0.png) |
| {{Rune}}| ![icon_4_5](https://user-images.githubusercontent.com/245725/98408003-d82a2a00-2070-11eb-89dc-3ccee4f9bc5e.png) |
| {{Card}}| ![icon_4_6](https://user-images.githubusercontent.com/245725/98408004-d82a2a00-2070-11eb-8638-b3291f43688c.png) |
| {{RedCard}}| ![icon_4_7](https://user-images.githubusercontent.com/245725/98408005-d8c2c080-2070-11eb-9e34-b103f75d2ae2.png) |
| {{Pill}}| ![icon_4_8](https://user-images.githubusercontent.com/245725/98408006-d8c2c080-2070-11eb-946d-4b7c6ad6b17c.png) |
| {{Battery}}| ![icon_4_9](https://user-images.githubusercontent.com/245725/98408007-d8c2c080-2070-11eb-8eb7-0115e8f9dd11.png) |
| {{PoopPickup}}| ![icon_4_10](https://user-images.githubusercontent.com/73142552/158035947-4bcb8740-78ec-4931-9f27-6a24fc247985.png)|
| {{GrabBag}}| ![icon_4_11](https://user-images.githubusercontent.com/73142552/158035974-059e2f3f-26ed-4302-b846-012c551ef75c.png) |
| {{BlackSack}}| ![icon_4_12](https://user-images.githubusercontent.com/73142552/158035992-749b7ee1-e4c1-4ba1-973d-78236aeb9e7c.png) |

#### Machines
| Markup | Icon |
| :--: | :--: |
| {{Slotmachine}}| ![icon_6_3](https://user-images.githubusercontent.com/245725/98408028-dc564780-2070-11eb-81d0-818b61840e93.png) |
| {{BloodDonationMachine}}| ![icon_6_4](https://user-images.githubusercontent.com/73142552/158036225-07ab8d03-9977-43a1-8c73-b552ceb059bf.png) |
| {{FortuneTeller}}| ![FortuneTeller](https://user-images.githubusercontent.com/73142552/158036390-2290f3a4-a8f6-4799-bc62-c4c655b4347c.png) |
| {{Confessional}}| ![image](https://user-images.githubusercontent.com/73142552/158036420-5a77d38e-37e1-44b2-a186-97a6ae81ba03.png) |
| {{DonationMachine}}| ![image](https://user-images.githubusercontent.com/73142552/158036437-f1360732-346d-45e3-adf2-ed9d6daf3f5d.png) |
| {{RestockMachine}}| ![image](https://user-images.githubusercontent.com/73142552/158036573-b4b3df28-5f2e-43c7-a6cc-eca787998169.png) |
| {{Mirror}}| ![image](https://user-images.githubusercontent.com/73142552/158036596-e70a866a-aab7-42a5-abfe-052dc9b2c036.png) |
| {{CraneGame}}| ![image](https://user-images.githubusercontent.com/73142552/158036613-efde8c3e-4e69-4381-8944-ceda9fc55e14.png) |

#### Beggars
| Markup | Icon |
| :--: | :--: |
| {{Beggar}}| ![image](https://user-images.githubusercontent.com/73142552/158036811-89cc90f2-7736-481e-9434-b72f3fb95745.png) |
| {{DemonBeggar}}| ![image](https://user-images.githubusercontent.com/73142552/158036822-ad731bef-09a0-41c8-aacf-e200f28f1112.png) |
| {{BatteryBeggar}}| ![image](https://user-images.githubusercontent.com/73142552/158036853-fcb33df9-4461-42ce-947c-2c3c5ca0950b.png) |
| {{KeyBeggar}}| ![image](https://user-images.githubusercontent.com/73142552/158036941-4c911acb-86e6-48bb-9fb8-9ca4c94ee5fc.png) |
| {{BombBeggar}}| ![image](https://user-images.githubusercontent.com/73142552/158036964-0aa33475-762d-46e4-8ac0-9f271246b269.png) |
| {{RottenBeggar}}| ![image](https://user-images.githubusercontent.com/73142552/158036982-6a27401e-f487-454e-9291-d37c898736fb.png) |

#### Chests
| Markup | Icon |
| :--: | :--: |
| {{Chest}}| ![image](https://user-images.githubusercontent.com/73142552/158037025-8bc75dfd-0e86-4a56-bf3e-11c7359a9b70.png) |
| {{GoldenChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037074-6799b676-8500-4b08-a6c8-21649b548d95.png) |
| {{RedChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037086-67505b16-b368-4378-a41b-67237535c642.png) |
| {{SpikedChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037097-a52e4cac-0881-41a8-9185-cd07e8433d23.png) |
| {{TrapChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037110-9e3dad9a-48ad-41d9-ae00-89980abe3ba0.png) |
| {{HolyChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037135-68fbe25b-d67d-409a-8a95-61ae1bc01b49.png) |
| {{WoodenChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037158-f1156b1a-61e6-4e14-a4f8-0c2e3553dd39.png) |
| {{StoneChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037167-34c96311-06c7-42ce-8bf5-0b31a8793e7a.png) |
| {{HauntedChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037220-9d98f5db-ea49-4079-ac7e-9cf51bfcdf5a.png) |
| {{DirtyChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037235-7cdcf8a3-4fab-424f-9641-8e2b2e622538.png) |
| {{MegaChest}}| ![image](https://user-images.githubusercontent.com/73142552/158037252-7167b0ff-655e-4551-81d0-1bccf270e6f6.png) |

#### Room & Map Icons
| Markup | Icon |
| :--: | :--: |
| {{Shop}}| ![icon_5_0](https://user-images.githubusercontent.com/245725/98408009-d95b5700-2070-11eb-8a4a-154216a56ca3.png) |
| {{SecretRoom}}| ![icon_5_1](https://user-images.githubusercontent.com/245725/98408010-d95b5700-2070-11eb-991a-22405b13f691.png) |
| {{SuperSecretRoom}}| ![icon_5_2](https://user-images.githubusercontent.com/245725/98408011-d9f3ed80-2070-11eb-9bad-99761a80f9ef.png) |
| {{Library}}| ![icon_5_3](https://user-images.githubusercontent.com/245725/98408012-d9f3ed80-2070-11eb-8a26-e83940423398.png) |
| {{TreasureRoom}}| ![icon_5_4](https://user-images.githubusercontent.com/245725/98408013-d9f3ed80-2070-11eb-9d26-53cfabbdef07.png) |
| {{AngelRoom}}| ![icon_5_5](https://user-images.githubusercontent.com/245725/98408014-da8c8400-2070-11eb-9629-db8951c1ccd4.png) |
| {{DevilRoom}}|![icon_5_10](https://user-images.githubusercontent.com/245725/98408023-dbbdb100-2070-11eb-95ee-14cfa347f86a.png)  |
| {{MiniBoss}}| ![icon_5_6](https://user-images.githubusercontent.com/245725/98408017-da8c8400-2070-11eb-99e9-631851029715.png)|
| {{BossRoom}}| ![icon_5_7](https://user-images.githubusercontent.com/245725/98408019-db251a80-2070-11eb-8ec7-1c562ddc76d4.png) |
| {{ChallengeRoom}}| ![icon_5_8](https://user-images.githubusercontent.com/245725/98408020-db251a80-2070-11eb-8bea-3524e17a96ff.png) |
| {{BossRushRoom}}| ![icon_5_9](https://user-images.githubusercontent.com/245725/98408022-db251a80-2070-11eb-8cb6-19e4b421bbeb.png)|
| {{CursedRoom}}| ![icon_6_0](https://user-images.githubusercontent.com/245725/98408024-dbbdb100-2070-11eb-9d0a-1b7360d335c7.png) |
| {{SacrificeRoom}}| ![icon_6_1](https://user-images.githubusercontent.com/245725/98408025-dc564780-2070-11eb-9c14-4c9710128460.png) |
| {{ArcadeRoom}}| ![icon_6_5](https://user-images.githubusercontent.com/245725/98408030-dceede00-2070-11eb-936e-4d5f60948b50.png) |
| {{GreedTreasureRoom}}| ![icon_6_6](https://user-images.githubusercontent.com/245725/98408031-dd877480-2070-11eb-9d10-41a7544d8362.png) |
| {{DiceRoom}}| ![icon_6_7](https://user-images.githubusercontent.com/245725/98408032-dd877480-2070-11eb-8e78-b226bb92c78c.png) |
| {{ChestRoom}}| ![icon_6_8](https://user-images.githubusercontent.com/245725/98408034-de200b00-2070-11eb-9fa8-501e2beba84a.png) |
| {{IsaacsRoom}}| ![icon_6_9](https://user-images.githubusercontent.com/245725/98408035-de200b00-2070-11eb-98f6-bc4417a0137c.png) |
| {{BarrenRoom}}| ![icon_6_10](https://user-images.githubusercontent.com/245725/98408036-deb8a180-2070-11eb-8733-1a28db9d4ca0.png) |
| {{UltraSecretRoom}}| ![image](https://user-images.githubusercontent.com/73142552/158037328-bc8282c7-1401-4431-9ec1-a0fd5cbedaad.png) |
| {{Planetarium}}| ![image](https://user-images.githubusercontent.com/73142552/158037345-dc34e2c8-af13-4abb-8d0c-21bbdb546207.png) |
| {{MirrorRoom}}| ![image](https://user-images.githubusercontent.com/73142552/158037525-3e0a6814-8c53-455b-9756-919acdec5743.png) |
| {{MinecartRoom}}| ![image](https://user-images.githubusercontent.com/73142552/158037556-1e58cda7-6cd7-4957-95ed-721895b2ad93.png) |
| {{LadderRoom}}| ![image](https://user-images.githubusercontent.com/73142552/158037574-a41d8242-ea82-469d-982a-5f9d53f383a4.png) |
| {{PoopRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037354-33cb7db2-e811-498a-951a-18918929c88b.png) |
| {{RedChestRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037371-1c6f04b6-638e-495b-a207-c54fedcb3404.png) |
| {{GoldenChestRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037406-47ba49a4-d121-416c-9a37-86a70bef1ec4.png) |
| {{ChestRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037422-41785d30-adf9-40ea-927d-6d7e901d5e72.png) |
| {{StoneChestRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037444-3605f6b4-6e04-4b22-9416-ecbae093687c.png) |
| {{SpikedChestRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037601-f8789974-e511-4cc1-a498-ecc84377971b.png) |
| {{HolyChestRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037471-20c8074b-cd38-4ec6-8e17-b5dd1aafd413.png) |
| {{WoodenChestRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037490-3eb1545d-7300-4bcc-95a1-e2f71601ddb9.png) |
| {{MegaChestRoomIcon}}| ![image](https://user-images.githubusercontent.com/73142552/158037503-9c79c138-7434-4611-b169-ebae3642fd84.png) |

#### Stats
| Markup | Icon | Markup | Icon | Markup | Icon |
| :--: | :--: | :--: | :--: | :--: | :--: |
| {{Damage}} | ![image](https://user-images.githubusercontent.com/73142552/158037884-6e12036f-846e-4a13-b698-6637875d856e.png) | {{DamageSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041578-e4ab104e-00ae-47f3-a161-eef0622e328a.png) | {{DamageAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041365-e2766620-3349-4f44-93df-429ba16106bc.png) |
| {{Speed}} | ![image](https://user-images.githubusercontent.com/73142552/158037900-221a582a-72aa-4752-9f8f-32314774ccc4.png) | {{SpeedSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041586-779b7d75-7bd4-4b40-ac3e-1419ebda6f32.png) | {{SpeedAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041397-d341cc92-81cb-493b-a269-ff5295123e13.png) |
| {{Tears}} | ![image](https://user-images.githubusercontent.com/73142552/158037916-006ec9a1-6ea6-49b5-8c65-89b4e0133738.png) | {{TearsSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041593-0cab5624-862f-48f1-ad23-4faa4b068dbc.png) | {{TearsAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041407-b150b5e1-f9ed-49e4-ae9b-a3a7c22ef9df.png) |
| {{Range}} | ![image](https://user-images.githubusercontent.com/73142552/158037948-5b3cc511-fcf4-46a6-a6c5-4d1cd8ff66bf.png) | {{RangeSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041606-d40edc01-a974-4105-8073-7b0e02a0cc62.png) | {{RangeAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041422-bdab63cf-2b52-42fa-b97d-395b7529d926.png) |
| {{Shotspeed}} | ![image](https://user-images.githubusercontent.com/73142552/158038241-822b9499-28da-478a-8bd7-545962c385d4.png) | {{ShotspeedSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041614-bcb1d4dc-0493-4005-a272-2cab5c94b300.png) | {{ShotspeedAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041427-f78171df-c674-4e9e-b929-4d11e4345c7d.png) |
| {{Luck}} | ![image](https://user-images.githubusercontent.com/73142552/158037994-723407d2-5e89-4c8e-b06c-4aaca7a7aa95.png) | {{LuckSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041629-6ced98fe-7565-47a3-96b2-bc3c44c8c873.png) | {{LuckAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041472-107c8164-c589-4ad3-9b31-032fd02bd05e.png) |
| {{AngelChance}} | ![image](https://user-images.githubusercontent.com/73142552/158038011-d6e87c4d-4b50-4aad-a648-78daaaf5cfc3.png) | {{AngelChanceSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041640-983504c0-ac80-44eb-9468-6d439e96be57.png) | {{AngelChanceAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041476-4b745a8f-355c-43bc-8b63-1037142c0329.png) |
| {{DevilChance}} | ![image](https://user-images.githubusercontent.com/73142552/158038027-f79ed797-1883-49bf-92a6-f57c8e06437e.png) | {{DevilChanceSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041648-9f7c587e-b314-41f0-83bb-92b213f13c19.png) | {{DevilChanceAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041482-a470af0b-836e-4a4d-aab4-304df8f9c15c.png) |
| {{AngelDevilChance}} | ![image](https://user-images.githubusercontent.com/73142552/158038054-6c36aa8b-b54b-4b1e-9e46-d9c4e9340f05.png) | {{AngelDevilChanceSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041663-0e39ebc9-623c-4f36-9a16-080ac5650710.png) | None | X |
| {{PlanetariumChance}} | ![image](https://user-images.githubusercontent.com/73142552/158038134-c17b19b3-ed51-475d-99d0-585cbd89c105.png) | {{PlanetariumChanceSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041668-6f82b285-eeee-4493-a493-f00ee424844b.png) | None | X |
| {{TreasureRoomChance}} | ![image](https://user-images.githubusercontent.com/73142552/158038143-130e0f0e-6c6a-4eb3-be14-707ff871b801.png) | {{TreasureRoomChanceSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041676-1524afb5-2b07-49e9-a2fe-35a0540175bf.png) | None | X |
| {{Tearsize}} | ![image](https://user-images.githubusercontent.com/73142552/158038223-0d9276f2-9d7b-4dc8-bfda-e9a35f382a96.png) | {{TearsizeSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158041681-0687f180-2d5c-4717-847d-4ac0d993e18b.png) | {{TearsizeAB}} | ![image](https://user-images.githubusercontent.com/73142552/158041495-0cbd1463-a41f-40f2-b314-6dc424722583.png) |


#### Status effects
| Markup | Icon |
| :--: | :--: |
| {{DeathMark}} | ![image](https://user-images.githubusercontent.com/73142552/158041848-639432f2-942f-4f15-a667-d6ea771fae5f.png) |
| {{Magnetize}} | ![image](https://user-images.githubusercontent.com/73142552/158041796-8a4582dd-2934-4e17-98e6-3fbeb485bc94.png) |
| {{Slow}} | ![image](https://user-images.githubusercontent.com/73142552/158041787-40b17ccb-8a13-428a-95d0-53c019fe2543.png) |
| {{Confusion}} | ![image](https://user-images.githubusercontent.com/73142552/158041851-400b4ac9-ff78-4f01-817a-c6b260734bb0.png) |
| {{Crown}} | ![image](https://user-images.githubusercontent.com/73142552/158041768-9a68dccd-9cb4-447b-a85e-a59f5ffdb612.png) |
| {{Burning}} | ![image](https://user-images.githubusercontent.com/73142552/158041763-0034fa96-f90b-488d-bf08-48af38efdada.png) |
| {{BrimstoneCurse}} | ![image](https://user-images.githubusercontent.com/73142552/158041803-00e6ade6-ec28-4f39-bed5-6861eaeea917.png) |
| {{BleedingOut}} | ![image](https://user-images.githubusercontent.com/73142552/158041818-bb2553f8-b79f-46d6-ac93-3d2aba9af680.png) |
| {{Bait}} | ![image](https://user-images.githubusercontent.com/73142552/158041826-93d1d089-0464-45f6-ad7a-ddf95fbb57e6.png) |
| {{Charm}} | ![image](https://user-images.githubusercontent.com/73142552/158041753-2d5ce2c9-1462-42d5-a475-83241380c9e4.png) |
| {{Fear}} | ![image](https://user-images.githubusercontent.com/73142552/158041780-df718997-f122-4cee-ac10-e1562be3c43e.png) |
| {{Weakness}} | ![image](https://user-images.githubusercontent.com/73142552/158041835-050c6fb1-d09c-47cb-825f-e4053ea4dfef.png) |
| {{Freezing}} | ![image](https://user-images.githubusercontent.com/73142552/158041862-30c0a232-c559-48cb-bd93-410edef52cad.png) |
| {{Poison}} | ![image](https://user-images.githubusercontent.com/73142552/158041783-f99be6b8-9436-432f-bbef-1cdd789b2e7a.png) |

#### Curses
| Markup | Icon | Markup | Icon |
| :--: | :--: | :--: | :--: |
| {{CurseDarkness}} | ![image](https://user-images.githubusercontent.com/73142552/158042088-7b22e0aa-e28d-407b-a4c1-b73ac01f4183.png) | {{CurseDarknessSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042336-00d6a06b-118f-45b4-8bc9-e364f8fd7359.png) |
| {{CurseLabyrinth}} | ![image](https://user-images.githubusercontent.com/73142552/158042094-d3e91cd8-2bdd-4731-8946-daf1ffa6c50b.png) | {{CurseLabyrinthSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042346-6dd59f52-b281-4b71-9f94-e417d6976044.png) |
| {{CurseLost}} | ![image](https://user-images.githubusercontent.com/73142552/158042099-f7a71326-f0fc-438a-b21c-cb8df1603457.png) | {{CurseLostSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042354-00bce6f6-023f-4574-9e12-15ad8f2544e8.png) |
| {{CurseUnknown}} | ![image](https://user-images.githubusercontent.com/73142552/158042115-75cc0644-fac2-4712-a535-78c26d6d94e7.png) | {{CurseUnknownSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042361-b4fe87ee-24c7-4aa3-a2ae-a9bb4c4a1f99.png) |
| {{CurseCursed}} | ![image](https://user-images.githubusercontent.com/73142552/158042300-fa592d33-45c6-4ed5-b337-65b3560c4d11.png) | {{CurseCursedSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042368-963d752c-81c7-4f97-aefa-f4a8571211b5.png) |
| {{CurseMaze}} | ![image](https://user-images.githubusercontent.com/73142552/158042308-6b068bb7-5a16-4afa-a40e-8f276c110707.png) | {{CurseMazeSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042374-083ee47d-3255-4c06-8041-88afe0255baa.png) |
| {{CurseBlind}} | ![image](https://user-images.githubusercontent.com/73142552/158042317-0420bc61-b6c8-47fd-b51d-1e5ed34906d3.png) | {{CurseBlindSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042381-930ded30-3ccc-40d8-aeda-b561bc07373f.png) |
| {{CurseGiant}} | ![image](https://user-images.githubusercontent.com/73142552/158042328-742791de-7e8c-48d6-aa01-7440d48f62b2.png) | {{CurseGiantSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042389-862de614-ff05-4660-a4df-05762ede1196.png) |

#### Major bosses
| Markup | Icon | Markup | Icon |
| :--: | :--: | :--: | :--: |
| {{MomBoss}} | ![image](https://user-images.githubusercontent.com/73142552/158042465-97156895-9d5a-4191-af21-a9e38e367d03.png) | {{MomBossSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042542-51c04f5e-c811-47a0-ba8c-ee5d09499fab.png) |
| {{MomsHeart}} | ![image](https://user-images.githubusercontent.com/73142552/158042471-6e48a828-5de0-4f64-b23a-d57d4ae24887.png) | {{MomsHeartSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042547-3780dbc2-ce62-42ef-a4c0-076fb59e7f26.png) |
| {{Satan}} | ![image](https://user-images.githubusercontent.com/73142552/158042479-a7b5d893-fdc3-4817-bd50-4ec88b45e932.png) | {{SatanSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042650-c5ec5d4c-0dfe-45a5-b38a-fc57d9b1de24.png) |
| {{Isaac}} | ![image](https://user-images.githubusercontent.com/73142552/158042488-bf1a6589-fc82-4424-98c2-40cad56c69b0.png) | {{IsaacSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042562-899c36c0-6687-428e-9fd0-58916609a2c1.png) |
| {{Delirium}} | ![image](https://user-images.githubusercontent.com/73142552/158042492-d450b8c2-4b8b-4610-9591-146cfecba394.png) | {{DeliriumSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042604-53b7ac71-9d14-4c70-849a-75aa5d0c0223.png) |
| {{Hush}} | ![image](https://user-images.githubusercontent.com/73142552/158042507-500a6e0d-0be9-4d1a-b29c-f35505c23910.png) | {{HushSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042657-2b966e11-6283-4277-ad3a-a9b16cc9ea76.png) |
| {{Mother}} | ![image](https://user-images.githubusercontent.com/73142552/158042500-0e5ad20f-0568-4734-9f75-6659e0c6aae2.png) | {{MotherSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042634-1e3751fe-391b-443d-bc91-206e0d4b34e0.png) |
| {{BlueBaby}} | ![image](https://user-images.githubusercontent.com/73142552/158042513-b98ba847-9847-4c1c-a90a-82d933e3244a.png) | {{BlueBabySmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042594-7096d3e8-6fe8-4220-a2ee-2be6cedc2efd.png) |
| {{TheLamb}} | ![image](https://user-images.githubusercontent.com/73142552/158042522-41954890-dc0e-4417-880b-306556c5bd00.png) | {{TheLambSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042615-ae2040ec-bf97-4258-8eb9-fb139c8eafe9.png) |
| {{MegaSatan}} | ![image](https://user-images.githubusercontent.com/73142552/158042531-c4590e0e-6754-4a76-9aa8-834818ef3e48.png) | {{MegaSatanSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042642-315b6c50-db39-47e3-81b0-f253056a9f02.png) |

#### Miscellaneous icons
| Markup | Icon | Markup | Icon |
| :--: | :--: | :--: | :--: |
| {{Timer}} | ![image](https://user-images.githubusercontent.com/73142552/158042777-e65631f3-4797-44e6-afa9-9789ad60d8ad.png) | {{TimerSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042832-25190562-1080-4f26-9ad7-66a54045dc0c.png) |
| {{HardMode}} | ![image](https://user-images.githubusercontent.com/73142552/158042782-8f845187-2d20-4f74-9dcc-f64e3c86ae3e.png) | {{HardModeSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042843-ceef13b2-c1e8-4865-80a0-59c978d6d8ce.png) |
| {{GreedMode}} | ![image](https://user-images.githubusercontent.com/73142552/158042790-6b1618f1-831b-4803-a9d7-f345b4f7a5ce.png) | {{GreedModeSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042851-d67074b3-3925-4eb4-97c4-3d0ad62181db.png) |
| {{GreedierMode}} | ![image](https://user-images.githubusercontent.com/73142552/158042797-43debff0-ac12-42b7-ab2d-83fc5dfde7bd.png) | {{GreedierModeSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042857-b58b0898-0f6d-414f-8bc4-d80c2028d17d.png) |
| {{AchievementLocked}} | ![image](https://user-images.githubusercontent.com/73142552/158042801-c8330b89-552b-49f5-95c7-c602d153ffe4.png) | {{AchievementLockedSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042863-4a35805c-55fb-4f53-a22d-d5826c8c6a88.png) |
| {{VictoryLap}} | ![image](https://user-images.githubusercontent.com/73142552/158042811-06532d74-957e-4a3b-b304-d2cc62df309e.png) | {{VictoryLapSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042877-88961fde-3ce5-41e5-ba4f-9b0461556f41.png) |
| {{DailyRun}} | ![image](https://user-images.githubusercontent.com/73142552/158042818-2a8c57ef-1b09-496a-9e13-552bd1f52d6d.png) | {{DailyRunSmall}} | ![image](https://user-images.githubusercontent.com/73142552/158042881-fe80b23a-131b-4703-81c7-5ccbde1280e3.png) |
| {{DonationMachineJam}} | ![image](https://user-images.githubusercontent.com/73142552/158042825-bd9f13c5-5fea-459e-8ab2-8232cf2a5126.png) | {{Trophy}} | ![image](https://user-images.githubusercontent.com/73142552/158042891-2ff32726-7881-42b5-806a-d6dbeb18d01b.png) |

#### Transformation Icons
Any Icon can be used as a Transformation icon. See more details on that topic in the "Add transformations" topic
| Markup | Icon |
| :--: | :--: |
| {{CustomTransformation}}| ![image](https://user-images.githubusercontent.com/73142552/158042982-7042f55f-7989-4284-9e59-7fd8c1e25d59.png) |
| {{Guppy}}| ![image](https://user-images.githubusercontent.com/73142552/158042991-79fed7bf-a6cd-45ac-a917-b246612b56a4.png) |
| {{LordoftheFlies}}| ![image](https://user-images.githubusercontent.com/73142552/158043002-7bd13eef-7727-415c-9bc1-f8b16ff6207f.png) |
| {{FunGuy}}| ![image](https://user-images.githubusercontent.com/73142552/158043016-f9b1861a-b68f-4ae1-913c-da114422878d.png) |
| {{Seraphim}}| ![image](https://user-images.githubusercontent.com/73142552/158043025-b26232f8-f1ef-45ab-aa8b-681bac680c2e.png) |
| {{Bob}}| ![image](https://user-images.githubusercontent.com/73142552/158043033-edee0585-7b6c-4cab-b72d-4cf53920a3be.png) |
| {{Spun}}| ![image](https://user-images.githubusercontent.com/73142552/158043038-317c644a-9d20-4d53-b20d-87cda08755e2.png) |
| {{Mom}}| ![image](https://user-images.githubusercontent.com/73142552/158043046-a9e906f0-2ba1-451b-bb4d-7f2da927d5db.png) |
| {{Conjoined}}| ![image](https://user-images.githubusercontent.com/73142552/158043058-5e0b2af7-cc2f-4843-bfc1-d249de2c8699.png) |
| {{Leviathan}}| ![image](https://user-images.githubusercontent.com/73142552/158043067-2a2c8a40-b522-4a39-8731-99f03f425bd1.png) |
| {{OhCrap}}| ![image](https://user-images.githubusercontent.com/73142552/158043072-18f43b79-9fbb-476c-9419-74df6e9dbbed.png) |
| {{Bookworm}}| ![image](https://user-images.githubusercontent.com/73142552/158043078-b0339ab3-703e-4156-ac7d-2739e8bb84bb.png) |
| {{SpiderBaby}}| ![image](https://user-images.githubusercontent.com/73142552/158043088-44e893e3-87cb-4206-a8ae-ad93f76e7242.png) |
| {{SuperBum}}| ![image](https://user-images.githubusercontent.com/73142552/158043102-c742ca44-5280-4cb4-99da-428989dcd3ca.png) |
| {{Stompy}}| ![image](https://user-images.githubusercontent.com/73142552/158043114-93f94878-18e1-44b6-9f6e-3720ad330fdd.png) |
| {{Adult}}| ![image](https://user-images.githubusercontent.com/73142552/158043174-3545405d-c9a3-404d-a2e6-f17a167aa4b4.png) |

#### Room shape Icons
| Markup | Icon |
| :--: | :--: |
| {{Room}}| ![icon_7_0](https://user-images.githubusercontent.com/245725/98408037-deb8a180-2070-11eb-9b5d-7681dadb0cd0.png) |
| {{RoomSmallHorizontal}}| ![icon_7_1](https://user-images.githubusercontent.com/245725/98408039-deb8a180-2070-11eb-95e6-482a6246fcab.png) |
| {{RoomSmallVertical}}| ![icon_7_2](https://user-images.githubusercontent.com/245725/98408040-df513800-2070-11eb-9e7a-2fb314269dec.png) |
| {{RoomLongVertical}}| ![icon_7_3](https://user-images.githubusercontent.com/245725/98408044-df513800-2070-11eb-823e-f6fafb6ae793.png) |
| {{RoomLongHorizontal}}| ![icon_7_4](https://user-images.githubusercontent.com/245725/98408046-df513800-2070-11eb-915f-715c06170b80.png) |
| {{RoomLongThinVertical}}| ![icon_7_5](https://user-images.githubusercontent.com/245725/98408048-dfe9ce80-2070-11eb-99c7-9b2cf7f83d09.png) |
| {{RoomLongThinHorizontal}}| ![icon_7_6](https://user-images.githubusercontent.com/245725/98408049-dfe9ce80-2070-11eb-86fa-073f3f5ace70.png) |
| {{RoomXL}}| ![icon_7_7](https://user-images.githubusercontent.com/245725/98408051-e0826500-2070-11eb-906d-673b23e9922d.png) |
| {{RoomL}}| ![icon_7_8](https://user-images.githubusercontent.com/245725/98408053-e0826500-2070-11eb-9312-b1574eee1707.png) |
| {{RoomLTopLeft}}| ![icon_7_9](https://user-images.githubusercontent.com/245725/98408054-e11afb80-2070-11eb-8292-19c5a76fa131.png) |
| {{RoomLBottomLeft}}| ![icon_7_10](https://user-images.githubusercontent.com/245725/98408057-e11afb80-2070-11eb-912e-0e236362065b.png) |
| {{RoomLBottomRight}}| ![icon_7_11](https://user-images.githubusercontent.com/245725/98411883-2d693a00-2077-11eb-9da0-b3d67e688355.png)|

#### Player Icons
Player Icons are defined by `{{Player[PlayerType]}}` 
| Markup | Icon | Markup | Icon | Markup | Icon |
| :--: | :--: | :--: | :--: | :--: | :--: |
| {{Player0}}| ![row-1-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/4fe91733-0e63-447c-b4ef-cf2ec37385bd) | {{Player21}} | ![row-5-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/dc34f99e-c3ca-47f9-8bac-ec70f3b60ac9) | | |
| {{Player1}}| ![row-1-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/b15d61e9-36b5-446a-9ccd-7de16b17ae40) | {{Player22}} | ![row-5-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/722ec349-1899-4dc2-ac62-90516bbb47d9) | | |
| {{Player2}}| ![row-1-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/68149f0a-1e70-48c9-8750-f45e76064973) | {{Player23}} | ![row-5-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/4a460d49-d461-4832-a814-4e7608ee830a) | | |
| {{Player3}}| ![row-1-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/150da306-80f9-4071-ab3e-8aeb5af63731) | {{Player12}} {{Player24}} | ![row-5-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/ee770d0d-54a8-4846-a2d1-93744effe1d9) | | |
| {{Player4}}| ![row-1-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/21551661-3ec1-428e-a5f7-0a9d503f6c13) | {{Player25}} | ![row-5-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/3f3332ff-4704-4023-a7c6-0d6366586f59) | | |
| {{Player5}}| ![row-1-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/44969bbd-8fc1-4f9c-85b5-73f2576e266b) | {{Player26}} | ![row-5-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/d60e78e3-b178-4d9e-853c-2ba81efe99b0) | | |
| {{Player6}}| ![row-2-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/36e49ad4-0b20-4b23-9b7a-3b3a30055868) | {{Player27}} | ![row-6-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/b18af452-40f2-4771-94c3-2ce3f2810add) | | |
| {{Player7}}| ![row-2-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/d37b191a-159f-4b96-99cc-f2f906dc305c) | {{Player28}} | ![row-6-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/ece2a001-f3c3-4e34-8eb1-7e0569b04dce) | | |
| {{Player8}} {{Player11}}| ![row-2-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/4370e1ab-64b3-44ce-9dbf-f324e7e511f7) | {{Player29}} | ![row-6-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/30d32ebc-c166-47cb-9702-cd7cecbbe931) | {{Player38}} | ![row-4-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/b9542467-5360-4a7d-8181-55069a0c2745) |
| {{Player9}}| ![row-2-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/6d09f5d1-41e2-4078-aad3-14783317849d) | {{Player30}} | ![row-6-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/63b542d8-791a-495e-a8a6-c49bac08b3d7) | | |
| {{Player10}}| ![row-2-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/40f03749-a35a-4ea6-a23d-06dabe165e44) | {{Player31}} | ![row-6-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/4755f715-4994-448f-bc6b-54af4fdfa722) | | |
| {{Player13}}| ![row-2-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/48bec108-908c-4ecb-b9a8-cbc613770222) | {{Player32}} | ![row-6-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/fdc56268-8db1-4f2e-bb25-ca9de90cbcb6) | | |
| {{Player14}}| ![row-3-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/df63fbbc-a0bc-401e-82f0-07d86f022722) | {{Player33}} | ![row-7-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/8cb7c0db-db48-4cb8-8050-ed07f8c0238e) | | |
| {{Player15}}| ![row-3-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/f9552347-cfdf-4483-a68e-9280996dbd6e) | {{Player34}} | ![row-7-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/6fb97017-f217-4392-aa81-c99d75b31b8e) | | |
| {{Player16}}| ![row-3-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/e172a245-371a-4a2d-a697-9de305747ee2) | {{Player17}}| ![row-4-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/2dff9a49-d8a5-4358-96cf-44efab82c45e) | {{Player35}} {{Player40}} | ![row-7-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/e96c60e8-e249-4ad7-b2e6-507028c5b8ce) |
| {{Player18}}| ![row-3-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/be8a7aec-6eaf-4089-8be4-45e65e3263c3) | {{Player36}} | ![row-7-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/2ad47380-c8c0-4d62-b6a1-7005c1c52fdf) | | |
| {{Player19}}| ![row-3-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/603e19a0-af00-42ed-b611-8356c03b1ec4) | {{Player37}} | ![row-7-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/de475a70-830b-4898-bc1a-098864329002) | | | |
| {{Player20}}| ![row-3-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/6f71875f-6807-4931-bfad-7ae7568636b2) | {{Player39}} | ![row-7-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/cd80425d-b503-4ca9-bb23-162c2164d354) | |  |


#### Itempools
| Markup | Icon |
| :--: | :--: |
| {{ItemPoolTreasure}} | ![row-1-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/02f59cb0-d1e8-4bbc-81c2-c5fcea503676) |
| {{ItemPoolShop}} | ![row-1-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/9c78bdd8-e768-4ccb-a901-d29f879ccd8f) |
| {{ItemPoolBoss}} | ![row-1-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/ecfd5d71-3c98-416a-85cb-3ae3f75b6bc2) |
| {{ItemPoolDevil}} | ![row-1-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/d69fa636-9d0b-498a-a234-24500cb39690) |
| {{ItemPoolAngel}} | ![row-1-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/8c035620-1e09-4dcd-a306-51f37ed858a3) |
| {{ItemPoolSecret}} | ![row-1-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/b59ef1d1-479c-4f4a-b8ae-9197eba3390c) |
| {{ItemPoolLibrary}} | ![row-1-column-7](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/902447c5-f375-4301-9fa1-551d93e0a536) |
| {{ItemPoolShellGame}} | ![row-1-column-8](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/9f0b8387-7e91-47e7-beef-df906869cf18) |
| {{ItemPoolGoldenChest}} | ![row-2-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/3e6b94b0-aa79-4906-b0c9-ffe2b6b01ba6) |
| {{ItemPoolRedChest}}|  |
| {{ItemPoolBeggar}} | ![row-2-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/89ac4d09-e071-49e2-989b-72df2858b7bd) |
| {{ItemPoolDemonBeggar}} | ![row-2-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/c1a27633-3338-42f0-b7a2-bb097c4cd5d2) |
| {{ItemPoolCurse}} | ![row-2-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/a34364e3-abe2-40c8-a1d0-a2baee78fe7a) |
| {{ItemPoolKeyMaster}} | ![row-2-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/6f06ff7c-6448-47e7-b8a7-6b5834df84d0) |
| {{ItemPoolBombBum}} | ![row-2-column-7](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/98c80b79-608b-48e3-9c7d-cd24605bcd00) |
| {{ItemPoolMomsChest}} | ![row-2-column-8](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/8c88da70-e8be-4192-8d59-800bf0c4b59f) |
| {{ItemPoolGreedTreasure}} | ![row-3-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/72ef5710-d1bc-4544-98ef-3331a1bb8f67) |
| {{ItemPoolGreedShop}} | ![row-3-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/75d6cc09-adba-4347-9aaa-fdefaf69fe7a) |
| {{ItemPoolGreedBoss}} | ![row-3-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/d80dbae9-8790-4b7f-aa80-3911b2d57be9) |
| {{ItemPoolGreedDevil}} | ![row-3-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/2c5ceb2d-4974-40dc-a73b-bade8095adf8) |
| {{ItemPoolGreedAngel}} | ![row-3-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/64ea2863-9ab6-4d69-8d41-1d7ee58e2d97) |
| {{ItemPoolGreedCurse}} | ![row-3-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/67ea91da-4439-4207-b28e-2e2f45143d85) |
| {{ItemPoolGreedSecret}} | ![row-3-column-7](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/21f75559-b2c2-4b3f-80c6-75282156bfcd) |
| {{ItemPoolCraneGame}} | ![row-3-column-8](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/d7227e33-7146-4338-9329-a9b941903d56) |
| {{ItemPoolUltraSecret}} | ![row-4-column-1](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/3c8d7941-264a-4a07-8dc1-52114e3543eb) |
| {{ItemPoolBatteryBum}} | ![row-4-column-2](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/428f4947-e4ba-490e-b7ed-2010c4ab9b9f) |
| {{ItemPoolPlanetarium}} | ![row-4-column-3](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/92c28eeb-3ba3-4ceb-8fd6-b81984e39604) |
| {{ItemPoolOldChest}} | ![row-4-column-4](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/1f2b0558-364f-4c16-b58f-c360e7986bfd) |
| {{ItemPoolBabyShop}} | ![row-4-column-5](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/cef543e3-9c9d-4e02-b256-aa1ba7f61b3f) |
| {{ItemPoolWoodenChest}} | ![row-4-column-6](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/397f9cd6-a50f-4d5f-93ed-486f3a55bd10) |
| {{ItemPoolRottenBeggar}} | ![row-4-column-7](https://github.com/wofsauge/External-Item-Descriptions/assets/245725/53609ef6-ff7a-4f30-b4f3-6d5adaaecf2d) |