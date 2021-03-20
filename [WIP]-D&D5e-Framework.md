The D&D5e Framework is a stand-alone framework that can be used for any Dungeons and Dragons 5th edition campaign. In addition, we have developed it to be the foundation for other frameworks and drop-in resources.
# Installation
## Requirements
The D&D 5e Framework has no other dependencies beyond those artifacts referenced here.
## Contents
The framework consists of the following MapTool entities:
* Lib:DnD5e - This is the core library token
* Lib:CampaignPreferences - This is not a delivered library. Rather it will be created by the framework. **Preserve this token and avoid deleting or replacing it throughout the lifetime of the campaign.**
* Campaign Properties - These are normally delivered in the file DND5e.mtprops
* Campaign Macros - These are normally delivered in the file DND5e-Campaign.mtmacset
* GM Macros - These as DND5e-GM.mtmacset
## Installation
1. Import the Campaign Properties: Edit --> Campaign Properties --> Import
2. Drag the Lib:DnD5e token onto your designated Token Library map. See [RPTools Wiki for more information](https://wiki.rptools.info/index.php/Library_Token).
3. Import the campaign macros into the Campaign macro panel
4. Import the GM macros into the GM macro panel
5. Refresh the campaign by start or stopping the server, or reloading the campaign.

# Features
## Initiative
By default, Initiative is a Dexterity based check. There are three properties involved in the calculation of the a Token's initiative bonus: ability.initiative, bonus.initiative, and  proficiency.initiative.
### ability.initiative
By default, this property is "Dexterity". However, in the event another ability should be used to determine initiative for this token, this property should be set to one of the six abilities: Strength, Dexterity, Constitution, Intelligence, Wisdom, or Charisma. Note: This value can be overriden by the GM via a Campaign Preference.
### bonus.initiative
This is for any bonus granted to Initiative checks which are not based on ability or proficiency. This could be bonuses from race, class, equipment, or any other source. It does not include any ability bonus or proficiency.
### proficiency.initiative
This is expected to be one of the four "Proficiency Values": 0 (Not Proficient), 0.5 (Half-Proficient), 1 (Proficient), or 2 (Expert). While proficiency to Initiative is a rare ability, when granted, set this value to one of the four numeric values.
