# Icons

# Colors

# Shortcuts
Shortcuts are short strings that represent longer strings. Before rendering any line, the text will be preprocessed by replacing all shortcuts with their full-text representation.

Example: `↑` will be replaced with `{{ArrowUp}}` before any processing wll be done.

### Adding a new Shortcut
All shortcuts are stored in the `EID.TextReplacementPairs` table, which contains pairs of "Shortcut" and "Long-Text" strings.  

**Adding new shortcuts is only recommended, if you know what you are doing!**

### Example on adding a new Shortcut:
`table.insert(EID.TextReplacementPairs, {"Shortcut","long representation"})`

this will turn this description `this text has a Shortcut` into `this text has a long representation` 