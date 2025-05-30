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

Enby in the 'Burgh made a nice updated reference table for various body parts, make sure to check that out [here](https://docs.google.com/spreadsheets/d/e/2PACX-1vTemXI7wqj3LFEaBhsMZd3ABdETEMmnAONiNdZgsNw7GtkKMfmVFDLu2_13HCpX_t2eo4D4QCerbes8/pubhtml?gid=1074470193&amp;single=true)

The following fields are supported:

| Field Name | Value Range| Whats it for?  | Supports Custom Anim |
|-|-|---|-|
| Printable  | true/false | Defines if the personality should show up in the printing pod | - |
| Randomize | true/false | Randomize the individual body parts of the dupe | - |
| Starting Minion | true/false | Defines if the duplicant can show up in the starter screen | - |
| Model | `{ "Minion", "BionicMinion" }` | Defines the duplicant model. Omitting this entry will default to a standard duplicant|-|
|Name| string | sets the personality name | - |
|Description| string | sets the personality description | - |
| Gender| `{ "Female", "NB", "Male" }` | sets the duplicant gender, if left empty it defaults to `NB`| - |
| PersonalityType |`{ "Doofy", "Cool", "Grumpy", "Sweet" }`| old personalitytype system that got scrapped, doesnt do anything in vanilla (maybe a mod will make use of it), defaults to `Doofy`| - |
| CongenitalTrait | any trait id | a trait the duplicant is guaranteed to generate with. Example: frostproof on FPPs Freya| - |
| StressTrait | standard duplicants: `{"Aggressive", "StressVomiter", "UglyCrier", "BingeEater", "Banshee"}`, bionic duplicants: `{"StressShocker"}`| the stress reaction of the duplicant. bionic duplicants only have one type of stress reaction atm | - |
| JoyTrait |  standard duplicants: `{"BalloonArtist", "SparkleStreaker", "StickerBomber", "SuperProductive", "HappySinger"}`, bionic duplicants: `{"DataRainer", "RoboDancer"}`| the overjoyed response of the duplicant| - |
| StickerType | `{"sticker", "glitter", "glowinthedark"}`| defines the type of stickers the duplicant hands out. Only has an effect if the duplicant has the "StickerBomber" JoyTrait. Defaults to "sticker" if left empty| - |
|HeadShape| check reference sheet | The head (color/shape) of the duplicant | yes |
|Neck |check reference sheet | the neck scarf of the duplicants suit | no |
|Mouth |check reference sheet | the mouth and cheek color of the duplicant. If you make something custom here, make sure to also look into making a custom anim for SpeechMouth as well. Defaults to HeadShape as it shares the cheeks| yes |
|SpeechMouth|`{0,6,8}` or custom anim| if the duplicant has a custom mouth (mouth 6 (robo mouth) and 8 (mustache mouth)), it needs this value set or the dupe will revert to the default mouth in idle conversations. When using a custom anim (see SpeechMonitorKanimOverride), make sure this value points at the correct symbol in that kanim | (yes, see SpeechMonitorKanimOverride) |
| SpeechMonitorKanimOverride| valid kanim | This field allows to override the default SpeechMouth animation with a custom one. If you intent to create a custom anim here, use `anim_mouth_flap` as a starter point | defines one |
|Eyes|check reference sheet| the eyes of the duplicant | yes|
| Hair |check reference sheet| Hair (and everything else attached to the head) of the duplicant| yes |
| Body |check reference sheet| the main body of the duplicant | no |
| Belt |check reference sheet| the belt of the duplicant | no |
| Cuff |check reference sheet| the wrist cuffs of the duplicant. Ideally sync it with Hand| no |
| Foot|check reference sheet| the feet of the duplicant | no |
| Hand|check reference sheet| the gloves of the duplicant. Ideally sync it with Cuff | no |
| Pelvis|check reference sheet| the underwear of the duplicant. Ideally sync it with Leg| no |
| Leg|check reference sheet| the pants of the duplicant. Ideally sync it with Pelvis | no |
| ArmSkin|check reference sheet| the arm skin color of the duplicant in shorter outfits. Defaults to HeadShape value| no |
| LegSkin|check reference sheet| the leg skin color of the duplicant in shorter outfits. Defaults to HeadShape value| no |


