# Dupery (Fixed)

Welcome to the Dupery (Fixed) wiki!

This entry is focussed on the changes and adjustments I have done to keep the mod updated

To learn how to use the mod and the basics of creating and editing personalities, check out [Barleys original wiki](https://github.com/Barleytree/Dupery/wiki)

## Adjusted File Locations
previously, the OVERRIDE files were stored directly in the mod folder. This led to any changes getting deleted on mod update.
To avoid this issue in the future, these files have been moved to `mods/config/DuperyConfigs`, where they are safe from mod update influx.

Make sure you edit those files and not any remaining ones in the mod folder if you want to edit the personalities.

## Custom Bionic Duplicants
Dupery Fixed supports bionic duplicant personalities.
To define a custom personality as bionic, set the field `Model` to `BionicMinion`
More about that under "More Personality Fields"

## More Personality Fields
Dupery Fixed adds a number of new fields you can set to further customize your duplicants.
Fields marked as "Supports Custom Anim" can use fully custom made anims

The following fields are supported:



| Field Name | Value Range| Whats it for?  | Supports Custom Anim |
|---|---|---|---|
| Printable  | true/false | Defines if the personality should show up in the printing pod | - |
| Randomize | true/false | Randomize the individual body parts of the dupe | - |
| Starting Minion | true/false | Defines if the duplicant can show up in the starter screen | - |
| Model | `{ "Minion", "BionicMinion" }` | Defines the duplicant model. Omitting this entry will default to a standard duplicant|-|
|Name| string | sets the personality name | - |
|Description| string | sets the personality description | - |
| Gender| `{ "Female", "NB", "Male" }` | sets the duplicant gender, if left empty it defaults to `NB`| - |
| PersonalityType|` { "Doofy", "Cool", "Grumpy", "Sweet" }`| old personalitytype system that got scrapped, doesnt do anything in vanilla (maybe a mod will make use of it), defaults to `Doofy`| - |


