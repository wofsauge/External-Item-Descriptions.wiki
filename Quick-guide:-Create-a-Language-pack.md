## Description folders explained
 To find the description files, go into the folder of the mod and then into the "descriptions" folder. In there, there are two subfolders: "ab+", which contains all descriptions for ab+ content, and "rep", which contains descriptions relevant to Repentance. This includes new items and features, but also descriptions for existing items of which the effect got changed with Repentance.

## Create a new translation pack
0. Find out what your language code is. Language code for English is "en_us". For Hungarian it would be "hu_hu". More codes can be found here: http://www.lingoes.net/en/translator/langcode.htm
1. to create a new language file, you simply need to create a copy of the "en_us.lua" files of these folders and name them like your language code. for example: "hu_hu.lua" for Hungarian.
2. Open the renamed file and change every occurence of "en_us" with your language code. In this case "hu_hu"
3. Lastly, go into the "main.lua" file found in the mod folder and in line 4, add your language code to the table. Now you can set the eid_config.lua file to your new language
4. Optional: To add the language to MCM, you need to go into the "mod_config_menu.lua" file, line 185 and add your language to the "displayLanguage" table.

## How descriptions work
In general, a description entry is just a table with up to 3 values. It can look like this:

`{"2", "The Inner Eye", "Triple shot#↓ Tears down"},`

the first entry contains the id of the item and is purely informational. it makes it easier for us to navigate in the big files and find entries quicker.

the second entry is the item name EID will display in the given language. The name of the item therefore can be translated here.

the third entry is the most important. It is the description of the item. Some symbols have special usecases. For example: `#` starts a new bullet point, `!!!` turns into a single Yellow exclamation-mark, and `↑ ↓` Arrows are used for the green and red arrow icons. Additionally, text inside two curly brackets, for example `{{SecretRoom}}`, describe icons. Those should NOT be translated. 

More on the description topic can be found here: https://github.com/wofsauge/External-Item-Descriptions/wiki/Descriptions-and-Formatting