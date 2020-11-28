# Icons

# Colors
Color Markup works just the same as the Icon Markup. It is a specific string encased in `{{...}}`.

Markup colors either need to reference a KColor object, or a function that returns a KColor object.

Functions take one argument, which contains the "current" color as a KColor object.

#### Function Structure
`EID:addColor(Shortcut, KColor, Callback)`
* `Shortcut` : String that identifies this Markup object like: `{{YOURNAME}}`
* `KColor` : KColor Object that this color should represent. Argument will be ignored when a callback is defined
* `Callback` (Optional) : Function that should be called when this markup is called.
#### Example:
Adds color markup `{{ColorTwitterBlue}}` that looks like the blue of the Twitter logo
```lua
EID:addColor("ColorTwitterBlue", KColor(0, 0.671875, 0.9296875, 1, 0, 0, 0))
```
Adds color markup `{{ColorBlackBlink}}` that alters the text color every half second between white and black, while also keeping the Alpha value of the previously used color.
```lua
EID:addColor("ColorBlackBlink", nil, function(color)
		local maxAnimTime = 30
		local animTime = Game():GetFrameCount() % maxAnimTime
		color = EID:copyKColor(color) or EID:getTextColor()
		if animTime < maxAnimTime / 2 then
			color = KColor(0, 0, 0, 1 * color.Alpha, 0, 0, 0)
		else
			color = KColor(1, 1, 1, 1 * color.Alpha, 0, 0, 0)
		end
		return color
	end
)
```

# Shortcuts
Shortcuts are short strings that represent longer strings. Before rendering any line, the text will be preprocessed by replacing all shortcuts with their full-text representation.

Example: `↑` will be replaced with `{{ArrowUp}}` before any processing wll be done.

### Adding a new Shortcut
All shortcuts are stored in the `EID.TextReplacementPairs` table, which contains pairs of "Shortcut" and "Long-Text" strings.  

**_Adding new shortcuts is only recommended, if you know what you are doing!_**

#### Example:
`table.insert(EID.TextReplacementPairs, {"Shortcut","long representation"})`

This will turn this description `this text has a Shortcut` into `this text has a long representation` 