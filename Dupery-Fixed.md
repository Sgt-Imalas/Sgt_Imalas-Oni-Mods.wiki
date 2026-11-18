Welcome to the Dupery (Fixed) wiki!

This entry is focussed on the changes and adjustments I have done to keep the mod updated

To learn how to use the mod and the basics of creating and editing personalities, check out [Barleys original wiki](https://github.com/Barleytree/Dupery/wiki)

# Adjusted File Locations
previously, the OVERRIDE files were stored directly in the mod folder. This led to any changes getting deleted on mod update.

To avoid this issue in the future, these files have been moved to `mods/config/DuperyConfigs`, where they are safe from mod update influx.

Make sure you edit those files and not any remaining ones in the mod folder if you want to edit the personalities.


# Symbol loading from specific animations only
If you have a mod that also adds other types of animations, you might want to use this.

By default, dupery tries importing duplicant symbols from all animations it detects in the dupery addon's folders, this can cause issues with animations not meant for duplicants.

if you have a folder `/anims/dupery_anims`, this symbol loading will be limited to animation sitting inside that folder, all other subdirectories of `/anims/` will be ignored.

If you do not have such a folder, dupery will fall back to its default behavior of loading from all subdirectories (no change for existing mods needed).

# Translations
Dupery will automatically generate translation templates for dupery mods in a subfolder; 

`mods/Steam/{duperyMod}/strings/_template.pot`.

any translation files ({translationkey}.po) for a mod also belong in that folder, they do not get loaded from a shared template path

# Custom Bionic Duplicants

Dupery Fixed supports bionic duplicant personalities.

To define a custom personality as bionic, set the field `Model` to `BionicMinion`,
More about that under "More Personality Fields"

# Custom Amphibious Duplicants

Dupery Fixed supports amphibious duplicant personalities.

These require the [respective mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3753181401) to be active.

To define a custom personality as amphibious, set the field `Model` to `AquaticMinion`,
More about that under "More Personality Fields"

# More Personality Fields

Dupery Fixed adds a number of new fields you can set to further customize your duplicants.

Fields marked as "Supports Custom Anim" can use fully custom made anims

Enby in the 'Burgh made a nice updated reference table for various body parts, make sure to check that out [here](https://docs.google.com/spreadsheets/d/e/2PACX-1vTemXI7wqj3LFEaBhsMZd3ABdETEMmnAONiNdZgsNw7GtkKMfmVFDLu2_13HCpX_t2eo4D4QCerbes8/pubhtml?gid=1074470193&amp;single=true)

![ONI_hair_vanilla_bionicupdate](https://github.com/user-attachments/assets/080b9bc5-0255-4f4e-968f-152d95e477f8)
![ONI_body_bionicupdate](https://github.com/user-attachments/assets/4e8848fe-df78-4378-bcb0-3309f788a9db)
![ONI_accessories_bionicupdate](https://github.com/user-attachments/assets/9ac3389f-5af6-4a86-a300-bb4a2e058a26)

The following fields are supported:

| Field Name | Value Range| Whats it for?  | Supports Custom Anim |
|-|-|---|-|
| Printable  | `{"true","false"}`| Defines if the personality should show up in the printing pod | - |
| Randomize | `{"true","false"}` | Randomize the individual body parts of the dupe | - |
| Starting Minion | `{"true","false"}` | Defines if the duplicant can show up in the starter screen | - |
| Model | `{ "Minion", "BionicMinion", "AquaticMinion"* }` | Defines the duplicant model. Omitting this entry will default to a standard duplicant, *"AquaticMinion" only valid with the respective mod enabled|-|
|Name| string | sets the personality name | - |
|Description| string | sets the personality description | - |
| Gender| `{ "Female", "NB", "Male" }` | sets the duplicant gender, if left empty it defaults to `NB`| - |
| PersonalityType |`{ "Doofy", "Cool", "Grumpy", "Sweet" }`| old personalitytype system that got scrapped, doesnt do anything in vanilla (maybe a mod will make use of it), defaults to `Doofy`| - |
| CongenitalTrait | any trait id | a trait the duplicant is guaranteed to generate with. Example: frostproof on FPPs Freya| - |
| StressTrait | standard duplicants: `{"Aggressive", "StressVomiter", "UglyCrier", "BingeEater", "Banshee"}`, bionic duplicants: `{"StressShocker"}`| the stress reaction of the duplicant. bionic duplicants only have one type of stress reaction atm | - |
| JoyTrait |  standard duplicants: `{"BalloonArtist", "SparkleStreaker", "StickerBomber", "SuperProductive", "HappySinger"}`, bionic duplicants: `{"DataRainer", "RoboDancer"}`| the overjoyed response of the duplicant| - |
| StickerType | `{"sticker", "glitter", "glowinthedark"}`| defines the type of stickers the duplicant hands out. Only has an effect if the duplicant has the "StickerBomber" JoyTrait. Defaults to "sticker" if left empty| - |
|HeadShape| check reference sheet | The head (color/shape) of the duplicant | yes |
|Neck |check reference sheet | the neck scarf of the duplicants suit | yes |
|Mouth |check reference sheet | the mouth and cheek color of the duplicant. If you make something custom here, make sure to also look into making a custom anim for SpeechMouth as well. if you make a custom mouth symbol override, also add one for cheeks. Defaults to HeadShape as it shares the cheeks| yes |
|SpeechMouth|`{0,6,8}` or custom index| if the duplicant has a custom mouth (mouth 6 (robo mouth) and 8 (mustache mouth)), it needs this value set or the dupe will revert to the default mouth in idle conversations. When using a custom anim, make sure this value points at the correct symbol in that kanim Check the Custom Anim section below! | yes|
|Eyes|check reference sheet| the eyes of the duplicant. If you make something custom here, make sure to also look into making a custom blinking anim. Check the Custom Anim section below! | yes|
| Hair |check reference sheet| Hair (and everything else attached to the head) of the duplicant| yes |
| Body |check reference sheet| the main body of the duplicant. if you have a custom body, make sure to include "torso" in its name | yes |
| Belt |check reference sheet| the belt of the duplicant | yes |
| Cuff |check reference sheet| the wrist cuffs of the duplicant. Ideally sync it with Hand| yes |
| Foot|check reference sheet| the feet of the duplicant | yes |
| Hand|check reference sheet| the gloves of the duplicant. Ideally sync it with Cuff | yes |
| Pelvis|check reference sheet| the underwear of the duplicant. Ideally sync it with Leg| yes |
| Leg|check reference sheet| the pants of the duplicant. Ideally sync it with Pelvis | yes |
| ArmSkin|check reference sheet| the arm skin color of the duplicant in shorter outfits. Check custom override section for custom anim! Defaults to HeadShape value| yes |
| LegSkin|check reference sheet| the leg skin color of the duplicant in shorter outfits. Defaults to HeadShape value| yes |

# Custom Override Considerations
## Custom Mouth / Headshape
If you decide to make a custom headshape with a new color, you might also want to add a custom Mouth anim, because a few mouth anims contain a skin colored cheek. There is also a separate "Cheek" symbol thats directly dependent on the mouth, so a custom mouth should also include custom cheek symbols in the custom kanim file.

My recommendation for these sort of custom anims is to take the game animation "head_swap" and convert it to scml.

Then delete all but 1 set of symbols and open it once in spriter. Save it as a new file, that new file will contain only one set of symbols in its data.

Next, rename the png files to your custom name (recommendation: powertools power rename) and open the scml file with a text editor (ideally notepad++ or VSCode) to apply the renaming there as well.

This ensures you keep the anchor points of the symbols saved.
The headshape should have the symbols 0 - 3, the cheek should have the symbols 15 and 16 and the custom mouth should have the symbols 0 - 54

## Custom Animations
Duplicants have a few separate animations that contain symbols. If you go for a custom symbol for one of the following, consider adding a anim to support these:

### Custom Eyes - Blinking
Duplicants blinking with their eyes is defined in the kanim "anim_blinks". 

Inside that kanim, there is one anim for each existing eye type in the format "eye_(number)"

If you have custom eyes, you want to include a clone of that kanim with the name "anim_{Eye}_blinks", with "Eye" being equal to your custom eye symbol name. Inside that kanim there should be a single animation with the same name as your Eye symbol.

Here's an unedited blink kanim: [anim_blinks.zip](https://github.com/user-attachments/files/20635964/anim_blinks.zip)

### Custom Mouth - Talking
When duplicants are idle talking to others, they do that via the external kanim "anim_mouth_flap".

If the mouth has some visible oddities to it that aren't just custom colored cheeks (like for example mouth 6, a custom shape), make sure to also include a custom variant of the "anim_mouth_flap" anim in your mod, named "anim_{Mouth}_flap", with {Mouth} being the string you have for your Mouth field.

Otherwise the dupe mouth will turn "normal" when it is holding downtime conversations.

The field SpeechMouth should point at the internal animation index of your new custom kanim (the example file below has 0, 6 and 8 in it)

Here's an unedited mouth flap kanim: [anim_mouth_flap.zip](https://github.com/user-attachments/files/20635996/anim_mouth_flap.zip)

## Custom Arm/Leg skin color
LegSkin and ArmSkin also share the skin color with the headshape, but are only visible in short custom clothing.

ArmSkin is split into two symbols, arm_lower_[X] and arm_upper_[X]. If you intend on making full body custom skin color, set the value for ArmSkin to "arm_[custom]", it will look for "arm_lower_[custom]" and "arm_upper_[custom]" symbol overrides automatically

# DreamIcons
Dreamicons are these icons used in the supply closet to represent duplicants:
<img width="379" alt="{FFC618EC-03F2-44C7-86A5-BD0049AED8D9}" src="https://github.com/user-attachments/assets/d644a260-407a-4789-9df0-7d1d9bb30f6e" />

Dupery Fixed features a (somewhat scuffed) automatic generation of these icons from the sprite sheets, but it also allows you to automatically load custom dream icons you created.

for that, create a new folder "dreamicons" inside your addon mods root directory (`[yourMod]/dreamicons`).

Put your custom dreamicon images into that folder, named in the format "dreamicon_[personality_id].png"

Dupery will then automatically load those icons and put them into the supply closet
