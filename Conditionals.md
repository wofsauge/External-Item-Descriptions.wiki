# Using conditionals

Conditionals add or change an item's description when a run-specific requirement is met. This guide documents the modder-facing helper functions and the lower-level conditional registration API.

Call these methods on `EID` after EID has loaded. In the signatures below, `?` means optional. Lua does not enforce these types; the types describe the values expected by the implementation. A `Yes*` text parameter can be `nil` when you intend to use an existing localization entry instead of registering custom text.

## IDs and common data types

- **Item ID:** A `number` is treated as a collectible ID. A `string` in `type.variant.subtype` format identifies a specific item of any supported type, such as a trinket. A string in `type.variant` format applies to an entire item type/variant in the lower-level API.
- **ID list:** Most registration methods accept one ID or a `table` of IDs. A list applies the condition to each listed item.
- **Character ID:** A `number`, normally a `PlayerType` constant, or a `table` of character IDs.
- **Text:** A `string`, a `table` in the formats described under [Text and formatting](#text-and-formatting), or `nil` when using an existing localization entry.
- **Extra options:** An optional Lua `table` controlling localization, text replacement, display, and priority. See [Extra options](#extra-options).

## Mod-friendly helper functions

These methods register supplied text in the selected language's `ConditionalDescs` table, so you usually do not need to add a localization entry yourself. Unless stated otherwise, the language defaults to `EID.DefaultLanguageCode`.

### `EID:addCondition`

Adds a line or replacement to an item's description when the player owns another item or a custom check succeeds.

**Signature**

```lua
EID:addCondition(ID, ownedID, text, replaceText?, language?, extraTable?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ID` | Item ID or ID list | Yes | Item description to conditionally modify. |
| `ownedID` | Item ID, ID list, or function | Yes | Item ownership requirement. A function is called with `(EID, descObj)` and should return a truthy value when the condition applies. |
| `text` | Text | Yes* | Text to append, or the first value used for replacement. `nil` can be used to resolve text through existing localization entries. |
| `replaceText` | `string` | No | If supplied, finds `text` in the description and replaces it with `replaceText`, instead of appending a line. |
| `language` | `string` | No | Language code for the registered text. |
| `extraTable` | `table` | No | Display and ordering options. |

**Example**

```lua
EID:addCondition(
	myItem,
	CollectibleType.COLLECTIBLE_BRIMSTONE,
	"Combines with Brimstone"
)

EID:addCondition(myItem, function(EID, descObj)
	return EID:IsGreedMode()
end, "{{GreedMode}} Has an additional effect in Greed Mode")
```

### `EID:addSynergyCondition`

Registers a two-way synergy. `text1` is used on `ID1` when `ID2` is owned; `text2` is used on `ID2` when `ID1` is owned. If `text2` is omitted, `text1` is used in both directions.

**Signature**

```lua
EID:addSynergyCondition(ID1, ID2, text1, text2?, language?, extraTable?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ID1` | Item ID or ID list | Yes | First item in the synergy. |
| `ID2` | Item ID or ID list | Yes | Second item in the synergy. |
| `text1` | Text | Yes* | Text for `ID1` when the player owns `ID2`. |
| `text2` | Text | No | Text for `ID2` when the player owns `ID1`; defaults to `text1`. |
| `language` | `string` | No | Language code for the registered text. |
| `extraTable` | `table` | No | Display and ordering options shared by both directions. |

**Example**

```lua
EID:addSynergyCondition(
	myItem,
	{ CollectibleType.COLLECTIBLE_BRIMSTONE, CollectibleType.COLLECTIBLE_SULFUR },
	"Combines with this laser",
	"Changes when combined with My Item"
)
```

### `EID:addSelfCondition`

Adds text when the player already owns the item being described. It is hidden in the Item Reminder.

**Signature**

```lua
EID:addSelfCondition(ownedID, text, language?, extraTable?, includeDiplopiaCrooked?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ownedID` | Item ID or ID list | Yes | Item(s) whose duplicate ownership triggers the condition. |
| `text` | Text | Yes* | Text to add or use for replacement. |
| `language` | `string` | No | Language code for the registered text. |
| `extraTable` | `table` | No | Display and ordering options. |
| `includeDiplopiaCrooked` | `boolean` | No | Defaults to `true`; also triggers while holding Diplopia or Crooked Penny. Set to `false` to disable those checks. |

**Example**

```lua
EID:addSelfCondition(myItem, "No effect from additional copies")

EID:addSelfCondition(myItem, "No effect from additional copies",
	nil, nil, false)
```

### `EID:addPlayerCondition`

Adds text when a specified character is present. The character's icon is used for the appended line.

**Signature**

```lua
EID:addPlayerCondition(ID, playerID, text, replaceText?, language?, extraTable?, includeTainted?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ID` | Item ID or ID list | Yes | Item description to conditionally modify. |
| `playerID` | Character ID or ID list | Yes | Character that triggers the condition. |
| `text` | Text | Yes* | Text to append, or the first value used for replacement. |
| `replaceText` | `string` | No | If supplied, finds `text` in the description and replaces it with `replaceText`. |
| `language` | `string` | No | Language code for the registered text. |
| `extraTable` | `table` | No | Display and ordering options. |
| `includeTainted` | `boolean` | No | Defaults to `true`; also matches the Tainted version of the specified base character when supported. |

**Example**

```lua
EID:addPlayerCondition(
	myItem,
	PlayerType.PLAYER_EVE,
	"Gives Eve an additional damage bonus"
)
```

### General-condition helpers

These methods add an entry to an existing general-condition localization table, such as the table used for Tarot Cloth or Car Battery effects. They do not create an ownership check; EID applies the general condition when its built-in mechanic is active.

#### `EID:addToGeneralCondition`

**Signature**

```lua
EID:addToGeneralCondition(ID, locTable, text, numberToDouble?, newNumber?, language?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ID` | Item ID | Yes | Item whose entry is being added to the general-condition table. |
| `locTable` | `string` | Yes | Name of the existing condition table to write to. |
| `text` | Text | Yes | Text to append after any replacement. |
| `numberToDouble` | `number` or `string` | No | Value to find in the original description. If provided, the helper builds a find-and-replace entry. |
| `newNumber` | `number` or `string` | No | Replacement for `numberToDouble`; defaults to `numberToDouble * 2` when omitted. Supply this when `numberToDouble` is a string. |
| `language` | `string` | No | Language code; defaults to `EID.DefaultLanguageCode`. |

**Example**

```lua
EID:addToGeneralCondition(
	myItem,
	"carBattery",
	"{{Speed}} Additional speed",
	0.15,
	0.3
)
```

#### Shortcuts for built-in general-condition tables

Each shortcut has the same signature and parameter types:

```lua
EID:addTarotClothBuffsCondition(ID, text, numberToDouble?, newNumber?, language?)
EID:addTarotClothBuffsABCondition(ID, text, numberToDouble?, newNumber?, language?)
EID:addCarBatteryCondition(ID, text, numberToDouble?, newNumber?, language?)
EID:addAbyssSynergiesCondition(ID, text, numberToDouble?, newNumber?, language?)
EID:addBookOfBelialBuffsCondition(ID, text, numberToDouble?, newNumber?, language?)
EID:addBingeEaterBuffsCondition(ID, text, numberToDouble?, newNumber?, language?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ID` | Item ID | Yes | Item whose entry is being added. |
| `text` | Text | Yes | Text to append after any replacement. |
| `numberToDouble` | `number` or `string` | No | Value to find and replace in the existing description. |
| `newNumber` | `number` or `string` | No | Replacement value; defaults to double `numberToDouble`. Supply this when `numberToDouble` is a string. |
| `language` | `string` | No | Language code; defaults to `EID.DefaultLanguageCode`. |

Each shortcut selects its correspondingly named table from the helper name: Tarot Cloth (`tarotClothBuffs`), Afterbirth+ Tarot Cloth (`tarotClothBuffsAB`), Car Battery (`carBattery`), Abyss (`abyssSynergies`), Book of Belial (`bookOfBelialBuffs`), or Binge Eater (`bingeEaterBuffs`).

**Example**

```lua
EID:addCarBatteryCondition(
	myItem,
	"{{Speed}} Additional speed",
	0.15,
	0.3
)
```

### Familiar-condition helpers

#### `EID:addBFFSCondition`

Adds a familiar description entry to the BFFS synergy table.

**Signature**

```lua
EID:addBFFSCondition(ID, text, numberToDouble?, newNumber?, language?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ID` | Collectible ID (`number`) or full item ID (`string`) | Yes | Familiar collectible. Numeric IDs are treated as collectibles; use a full ID string for another item type. |
| `text` | Text | Yes | Text to append after any replacement. |
| `numberToDouble` | `number` or `string` | No | Value to find and replace in the existing description. |
| `newNumber` | `number` or `string` | No | Replacement value; defaults to double `numberToDouble`. Supply this when `numberToDouble` is a string. |
| `language` | `string` | No | Language code; defaults to `EID.DefaultLanguageCode`. |

**Example**

```lua
EID:addBFFSCondition(myFamiliar, "Also benefits from BFFS")
```

#### `EID:addHiveMindCondition`

Adds a familiar description entry to the Hive Mind synergy table and marks the familiar as affected by Hive Mind.

**Signature**

```lua
EID:addHiveMindCondition(ID, text, numberToDouble?, newNumber?, language?, allowBFFS?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ID` | Collectible ID (`number`) or full item ID (`string`) | Yes | Familiar collectible. Numeric IDs are treated as collectibles; use a full ID string for another item type. |
| `text` | Text | Yes | Text to append after any replacement. |
| `numberToDouble` | `number` or `string` | No | Value to find and replace in the existing description. |
| `newNumber` | `number` or `string` | No | Replacement value; defaults to double `numberToDouble`. |
| `language` | `string` | No | Language code; defaults to `EID.DefaultLanguageCode`. |
| `allowBFFS` | `boolean` | No | Defaults to `true`; when `false`, the familiar is excluded from BFFS synergy handling. |

**Example**

```lua
EID:addHiveMindCondition(myFamiliar, "Also benefits from Hive Mind")
```

## Lower-level conditional registration API

Use these methods when the convenience helpers do not provide enough control. They look up conditional text in EID's localization tables instead of registering arbitrary text. Unless noted, a missing `extraTable` option uses EID's defaults.

### `EID:AddConditional`

Registers a condition function for one or more item descriptions.

**Signature**

```lua
EID:AddConditional(IDs, funcText, modText?, extraTable?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `IDs` | Item ID, type/variant string, or ID list | Yes | Item description(s) that the condition can modify. A `type.variant` string matches that entire type/variant. |
| `funcText` | Function | Yes | Called as `funcText(EID, descObj)`. A falsy result skips the condition. A truthy result applies it; a returned item ID can supply the line icon and `{1}` variable. |
| `modText` | `string`, function, or `nil` | No | Localization modifier/key. A function is called with `(EID, descObj)`. |
| `extraTable` | `table` | No | Localization and display options. |

With `modText`, EID first looks for `<type>.<variant>.<subtype> (<modText>)`, then the `modText` key. Without it, EID looks for the full item ID and then the subtype.

**Example**

```lua
EID:AddConditional(myItem, function(EID, descObj)
	return EID:IsGreedMode()
end, "MyItemGreedMode")
```

Add a matching `MyItemGreedMode` entry to `ConditionalDescs` in each language you support.

### `EID:AddItemConditional`

Registers a condition based on owning one or more items.

**Signature**

```lua
EID:AddItemConditional(IDs, ownedIDs, modText?, extraTable?, checkInReminder?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `IDs` | Item ID, type/variant string, or ID list | Yes | Description(s) that can be modified. |
| `ownedIDs` | Item ID or ID list | Yes | Owned item(s) that trigger the conditional. |
| `modText` | `string`, function, or `nil` | No | Localization modifier/key, passed through to `AddConditional`. |
| `extraTable` | `table` | No | Localization and display options. By default, the owned item's icon and name are used. |
| `checkInReminder` | `boolean` | No | Defaults to `true`; set to `false` when the synergy should not be checked in the Item Reminder. |

**Example**

```lua
EID:AddItemConditional(
	myItem,
	CollectibleType.COLLECTIBLE_BRIMSTONE,
	"MyItemBrimstone"
)
```

### `EID:AddSynergyConditional`

Registers item ownership conditions in both directions.

**Signature**

```lua
EID:AddSynergyConditional(
	IDs, ownedIDs, modText1?, modText2?,
	extraTable1?, extraTable2?, checkInReminder?
)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `IDs` | Item ID or ID list | Yes | First side of the synergy. |
| `ownedIDs` | Item ID or ID list | Yes | Second side; owning these triggers the condition on `IDs`. |
| `modText1` | `string`, function, or `nil` | No | Localization modifier/key for `IDs`. |
| `modText2` | `string`, function, or `nil` | No | Modifier/key for `ownedIDs`; defaults to `modText1`. |
| `extraTable1` | `table` | No | Options for the `IDs` side. |
| `extraTable2` | `table` | No | Options for the `ownedIDs` side; defaults to `extraTable1`. |
| `checkInReminder` | `boolean` | No | Passed to both item checks; defaults to `true`. |

**Example**

```lua
EID:AddSynergyConditional(
	myItem,
	CollectibleType.COLLECTIBLE_BRIMSTONE,
	"MyItemWithBrimstone",
	"BrimstoneWithMyItem"
)
```

### `EID:AddOneSidedSynergyConditional`

Like `AddSynergyConditional`, but uses the pedestal item's name for `{1}` on the first side of the synergy.

**Signature**

```lua
EID:AddOneSidedSynergyConditional(IDs, ownedIDs, modText, extraTable?, checkInReminder?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `IDs` | Item ID or ID list | Yes | First side of the synergy. |
| `ownedIDs` | Item ID or ID list | Yes | Second side; owning these triggers the condition. |
| `modText` | `string`, function, or `nil` | No | Localization modifier/key shared by both directions. Pass `nil` to look up the item ID/subtype directly. |
| `extraTable` | `table` | No | Options shared by both directions, with pedestal-name substitution added to the first side. |
| `checkInReminder` | `boolean` | No | Defaults to `true`. |

**Example**

```lua
EID:AddOneSidedSynergyConditional(
	myItem,
	CollectibleType.COLLECTIBLE_BRIMSTONE,
	"MyItemBrimstone"
)
```

### `EID:AddSelfConditional`

Registers an ownership condition for the same item being described. It never checks in the Item Reminder.

**Signature**

```lua
EID:AddSelfConditional(ownedIDs, modText?, extraTable?, includeDiplopia?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ownedIDs` | Item ID or ID list | Yes | Item(s) whose own copies trigger the condition. |
| `modText` | `string`, function, or `nil` | No | Localization modifier/key; `nil` looks up the item ID/subtype directly. |
| `extraTable` | `table` | No | Localization and display options. |
| `includeDiplopia` | `boolean` | No | Defaults to `true`; also checks Diplopia and Crooked Penny. |

**Example**

```lua
EID:AddSelfConditional(myItem, "MyItemDuplicate")
```

### `EID:AddPlayerConditional`

Registers a condition based on a player character being present.

**Signature**

```lua
EID:AddPlayerConditional(IDs, charIDs, modText?, extraTable?, includeTainted?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `IDs` | Item ID or ID list | Yes | Description(s) that can be modified. |
| `charIDs` | Character ID or ID list | Yes | Character(s) that trigger the condition. |
| `modText` | `string`, function, or `nil` | No | Localization modifier/key. Pass `nil` to look up the item ID/subtype directly. |
| `extraTable` | `table` | No | Localization and display options. By default, the character icon and name are used. |
| `includeTainted` | `boolean` | No | Defaults to `true`; also matches the Tainted version of a specified base character when supported. |

**Example**

```lua
EID:AddPlayerConditional(myItem, PlayerType.PLAYER_EVE, "MyItemAsEve")
```

### `EID:AddClosestPlayerConditional`

Registers a character condition that is applied only when the closest player to the pedestal matches one of the specified characters.

**Signature**

```lua
EID:AddClosestPlayerConditional(IDs, charIDs, modText, extraTable?, includeTainted?)
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `IDs` | Item ID or ID list | Yes | Description(s) that can be modified. |
| `charIDs` | Character ID or ID list | Yes | Character(s) that cause the condition to apply for the closest player. |
| `modText` | `string` or function | Yes | Localization modifier/key. A function is evaluated for the current description. This must return a value for the closest-character check to apply. |
| `extraTable` | `table` | No | Localization and display options. |
| `includeTainted` | `boolean` | No | Defaults to `true`; also matches Tainted versions when supported. |

**Example**

```lua
EID:AddClosestPlayerConditional(
	myItem,
	PlayerType.PLAYER_EVE,
	"MyItemAsClosestEve"
)
```

## Extra options

The low-level methods accept these common keys in `extraTable`:

| Option | Type | Purpose |
| --- | --- | --- |
| `locTable` | `string` | Localization table to search instead of `ConditionalDescs`. |
| `noTable` | `boolean` | Look up `modText` directly in the base localization tables. |
| `noFallback` | `boolean` | Prevent English fallback. Defaults to `true` for conditionals. |
| `variableText` | `string`, `table`, or function | Replaces `{1}` and, with a table, subsequent placeholders. A function receives `(EID, descObj)`. |
| `variableText2` | `string` | Supplies the second variable-text value. |
| `bulletpoint` | `string` | EID icon/name token shown before appended text. |
| `lineColor` | `string` | Color token for appended text. |
| `replaceColor` | `string` | Color token for text inserted by a find-and-replace. |
| `usePedestalName` | `boolean` | Use the described item's name for `{1}` in the one-sided synergy helper. |
| `useResult` | `boolean` | Use the condition function's returned value as the localization modifier/key. |
| `layer` | `number` | Priority; higher layers are evaluated first. Defaults to `0`. |
| `checkLayers` | `boolean` | Skip this condition if a higher-layer condition has already applied. |
| `uniqueID` | `string` | Allow at most one matching condition with this ID to print. |

## Text and formatting

- EID markup is supported in text: `{{Speed}}` inserts an icon and `#` creates a line break.
- A `string` appends text when used as a conditional description.
- A one-entry text `table` replaces the whole description.
- A table with two or more entries is interpreted as find-and-replace pairs. For example, `{ "old text", "new text", "another old string", "another replacement" }` performs two replacements. If there is an unmatched final entry, it is appended.
- In `addCondition` and `addPlayerCondition`, providing `replaceText` constructs a find-and-replace pair from the supplied `text` and `replaceText`.
- For the lower-level API, a `modText` key with an item-specific localization entry is looked up as `<type>.<variant>.<subtype> (<modText>)`, then as `<modText>`. Without `modText`, EID looks up the full item ID and then the subtype.
- Lower-level conditional entries do not fall back to English by default. Set `extraTable.noFallback = false` to enable that fallback.

See [`features/eid_conditionals_funcs.lua`](features/eid_conditionals_funcs.lua) for the implementation and the complete option behavior.
