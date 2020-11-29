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
* {{Blank}} = Invisible Icon 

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

| Markup | {{ColorTeal}} | {{ColorNavy}} | {{ColorOrange}} |
| :--: | :--: | :--: | :--: |
| Effect | Teal| Navy | Orange | 

#### Special Colors
The following colors are animated text effects. **Blink** and **Fade** can also be colored as seen in the example aboth, since they act as a secondary effect. They can therefore the combined with other colors or effects.
| Markup | {{ColorRainbow}} | {{ColorBlink}} | {{ColorFade}} |
| :--: | :--: | :--: | :--: |
| Effect | Rainbow effect| Text blinks in an interval | Texts fades in and out | 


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
| Markup | {{Collectible}} | {{Collectible[ITEMID]}} | {{Trinket}} | {{Trinket[ITEMID]}} | {{Card[ITEMID]}}| {{Pill[ITEMID]}}|
| :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| **Icon** | ![icon_6_2](https://user-images.githubusercontent.com/245725/98408026-dc564780-2070-11eb-8c89-56f0b50d25ae.png) | ![collectibles_001_thesadonion](https://user-images.githubusercontent.com/245725/98411483-6bb22980-2076-11eb-8cf0-944d8ff5d2b3.png) | ![icon_6_4](https://user-images.githubusercontent.com/245725/98408029-dceede00-2070-11eb-827a-a66e39d02b52.png) |![trinket_001_swallowedpenny](https://user-images.githubusercontent.com/245725/98411517-78368200-2076-11eb-8f6b-e67b6efb048b.png) |![card1](https://user-images.githubusercontent.com/245725/100550418-21d5f100-327a-11eb-8d66-e87b051ccfa5.png) (*)|![pill1](https://user-images.githubusercontent.com/245725/100550419-226e8780-327a-11eb-96b5-82c4c21beee1.png) (*)|

 (*) Cardfront and Pillcolor Sprites are not dynamic. New ones need to be added manually. See this Tutorial for help:  [Adding Pillcolors and Cardfront sprites](https://github.com/wofsauge/External-Item-Descriptions/wiki/Adding-Pillcolor--and-Cardfront--Icons)

**CardIDs:**

![cardIDs](https://user-images.githubusercontent.com/245725/100550747-4337dc80-327c-11eb-8ab6-7c61ff11d4f4.png)

**PillIDs:**

![pillIDs](https://user-images.githubusercontent.com/245725/100550797-b04b7200-327c-11eb-84f2-0a11e14933e7.png)

#### Numbers
| Markup | {{0}} | {{1}} | {{2}} | {{3}} | {{4}} | {{5}} | {{6}} | {{7}} | {{8}} | {{9}} | {{10}} | {{11}} | {{12}} |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| **Icon** | ![numbers_0_0](https://user-images.githubusercontent.com/245725/98407924-c183d300-2070-11eb-8c06-53882a505f1e.png) |![numbers_0_1](https://user-images.githubusercontent.com/245725/98407925-c21c6980-2070-11eb-9727-c236f5fd834b.png) |![numbers_0_2](https://user-images.githubusercontent.com/245725/98407927-c21c6980-2070-11eb-99c8-4517b1688f0a.png) |![numbers_0_3](https://user-images.githubusercontent.com/245725/98407929-c2b50000-2070-11eb-86b3-b88589ae09af.png) |![numbers_0_4](https://user-images.githubusercontent.com/245725/98407930-c2b50000-2070-11eb-860d-292f16b9113c.png) |![numbers_0_5](https://user-images.githubusercontent.com/245725/98407933-c34d9680-2070-11eb-89b0-5b2ec611607b.png) |![numbers_0_6](https://user-images.githubusercontent.com/245725/98407934-c34d9680-2070-11eb-85e1-ef03ed05c729.png) |![numbers_0_7](https://user-images.githubusercontent.com/245725/98407936-c34d9680-2070-11eb-857a-8b2b97d81ea4.png) |![numbers_0_8](https://user-images.githubusercontent.com/245725/98407938-c3e62d00-2070-11eb-8c76-a87a700dde9d.png) |![numbers_0_9](https://user-images.githubusercontent.com/245725/98407941-c3e62d00-2070-11eb-8ec1-1aab0b1651b4.png) |![numbers_0_10](https://user-images.githubusercontent.com/245725/98407942-c47ec380-2070-11eb-8e3c-13ed0381e0c5.png) |![numbers_0_11](https://user-images.githubusercontent.com/245725/98407943-c47ec380-2070-11eb-8e51-76919394bc1b.png) |![numbers_0_12](https://user-images.githubusercontent.com/245725/98407944-c47ec380-2070-11eb-92ed-31fa9c46cf7f.png) |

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
| {{Slotmachine}}| ![icon_6_3](https://user-images.githubusercontent.com/245725/98408028-dc564780-2070-11eb-81d0-818b61840e93.png)|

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

#### Transformation Icons
Any Icon can be used as a Transformation icon. See more details on that topic in the "Add transformations" topic
| Markup | Icon |
| :--: | :--: |
| {{CustomTransformation}}| ![transform_4_1](https://user-images.githubusercontent.com/245725/98424410-f05e7100-2091-11eb-8a6c-c86e628d84f9.png) |
| {{Guppy}}| ![transform_2_0](https://user-images.githubusercontent.com/245725/98424403-ee94ad80-2091-11eb-8d98-791b8019b194.png) |
| {{LordoftheFlies}}| ![transform_0_1](https://user-images.githubusercontent.com/245725/98424400-ed638080-2091-11eb-8e28-04ff80b78123.png) |
| {{FunGuy}}| ![transform_2_1](https://user-images.githubusercontent.com/245725/98424405-ef2d4400-2091-11eb-8e4b-0877e52121af.png) |
| {{Seraphim}}| ![transform_0_2](https://user-images.githubusercontent.com/245725/98424402-ee94ad80-2091-11eb-9a45-907b18777749.png) |
| {{Bob}}| ![transform_3_1](https://user-images.githubusercontent.com/245725/98424408-efc5da80-2091-11eb-9671-7d819144c141.png) |
| {{Spun}}| ![transform2_1_2](https://user-images.githubusercontent.com/245725/98424415-f0f70780-2091-11eb-9a9d-184ea32a4fa4.png) |
| {{Mom}}| ![transform_3_0](https://user-images.githubusercontent.com/245725/98424406-ef2d4400-2091-11eb-83c7-e952935c2633.png) |
| {{Conjoined}}| ![transform2_1_0](https://user-images.githubusercontent.com/245725/98424411-f05e7100-2091-11eb-9228-eaac3dc88862.png) |
| {{Leviathan}}| ![transform2_1_1](https://user-images.githubusercontent.com/245725/98424413-f05e7100-2091-11eb-9eed-bfd9b45e2f72.png) |
| {{OhCrap}}| ![transform2_2_2](https://user-images.githubusercontent.com/245725/98424416-f0f70780-2091-11eb-91e4-64aa33abf70e.png) |
| {{Bookworm}}| ![transform_4_0](https://user-images.githubusercontent.com/245725/98424409-efc5da80-2091-11eb-8ba4-cce444496ace.png) |
| {{SpiderBaby}}| ![transform2_3_2](https://user-images.githubusercontent.com/245725/98424418-f18f9e00-2091-11eb-93f9-b6f644d49d7b.png) |
| {{SuperBum}}| ![transform_0_0](https://user-images.githubusercontent.com/245725/98424420-f18f9e00-2091-11eb-90e8-c7c7f4b702ff.png) |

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