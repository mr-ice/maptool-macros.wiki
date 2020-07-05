# Installation
## Requirements
The D&D Beyond Framework ("DNDBeyond") is built on top of the DND5e base campaign. Before installing DNDBeyond, first ensure your campaign is based on DND5e. Further, the DNDBeyond framework consist of two artifacts: Lib-DNDBeyond.rptok and Lib-DNDBeyond.mtmacset. Building these artifacts is beyond the scope of this article.
## Installation
1. Drag the Lib-DNDBeyond.rptok onto any map in the Campaign. This map does not need to be visible to players.
1. Import DNDBeyond.mtmacset as Campaign macros. This is the best suited place for these macros as players must be able to execute them and should not have to import them locally as global or token macros.
1. Save the Campaign and reload it. This ensures the campaign setup script is executed, which happens automatically at startup. If you wish to skip this step, it can be done manually by executing the token macro "DNDBeyond Campaign Init".

You should now have three new Campaign macros:

![Campaign Macros](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_CampaignMacros.png)

While selecting the Lib:DnDBeyond token, you will see a myriad of macros in the Selection pane:

![Lib:DnDBeyond Token Macros](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_LibTokenMacros.png)

**Note:** Never allow the Campaign Macros or any of the Lib:DNDBeyond macros to become player editable. In order for them to work properly, they must execute as Trusted Macros. Allowing a player to take ownership of the token or be able to edit any of these macros will prevent the players from being able to execute these macros.
# Token Initialization
A token must be initialized in order to sync with with an existing D&D Beyond character.
1. Before initializing a token, you must first allow MapTool access to "Enable External Macro Access" via Edit --> Preferences --> Application tab
1. After creating the token via whatever means you prefer, select the token. You can confirm if a token is unitialized by examining the Properties tab of the token; it will lack most information.
![Blank Token](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_BlankToken.png)
1. While keeping the token highlighted, execute the Campaign macro "Initialize DNDBeyond Character".
1. At the prompt, input either the full URL to the D&D Beyond character or just provide the ID. Then acknowledge the following prompt.
![](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_CharacterIDPrompt.png)

1. After a few seconds, the initialization will finish and you will see a notification in the chat (to only yourself). An initialized token will now have its property sheet fully filled out. In addition, it will have a new group of macros categorized in the "D&D Beyond" section. Initialization is complete!

![Populated Token](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_PopulatedToken.png)

# Macro Features
## Campaign Macros

![DNDBeyond Campaign Macros](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_CampaignMacros.png)

### Initialize DNDBeyond Character
You're already familiar with this macro as it is required to initialize the token. As the D&D Beyond character progresses, this macro should be used as needed to fully refresh the token with updated information. A player may find need to run this macro once per game session, but ideally no more frequently than that.

Under the covers, this macro is capturing all of the character data from D&D Beyond and compiling it into a summarized version. That summarized version is stored on a private token property named 'dndb_BasicToon'. This is the known state of the D&D Beyond character.
### Quick Update
Quick Update is a watered down version of Initialize DNDBeyond Character. In Quick Update, the D&D Beyond character data is fetched, but only a subset of that data is compiled. The existing known state of the character is then updated with the new state. This macro is intended to be much quicker than the Initialize macro and will not show any confirmation prompt. This macro is intended to be used more frequently by players throughout a gaming session to update more volatile attributes like hit points and conditions.
### Reset Properties
This macro is what translates the known state of the D&D Beyond character to the token. This macro is relied upon by Quick Update and Initialize, but can be of use to the player as well. Should the player decide to manually modify any token properties, they can revert those changes to the last known state by using the Reset Properties macro.

## Personal Macros
Macros are generally self-explanatory. If you want to make a Saving Throw, click the Saving Throw macro. If you want to make a Skill Check, use the Skill Check macro. Most macros provide an option to "Save as Macro".

![Save as Macro](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_SaveAsMacro.png)

When this feature is enabled, the action just selected for this macro is saved as a specific action as a new, personal token macro. This new macro will always take that exact action, never prompting for input. The values for these personal macros are read from the token, so there is never a need to refresh these personal macros as character values change. Should you intentionally or accidentally delete a personal macro, recreating it is as simple as running the original macro with the same selections.

![Personal Insight Check w/ Advantage](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_PrivateSkillCheck.png)

## Attack Macros
Make Attack and Attack Config are two macros which deserve a bit more attention. When the token is synchronized with D&D Beyond, attacks that character can make are inferred and stored as part of the known state on the token. Given the endless possibilities of attack methods and modifiers, this inference is unlikely to be complete for quite some time. Therefore, not only can the player attack with the inferred attacks, they can also add and modify new attacks.
### Attack Config

![Attack Config prompt](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_AttackConfig.png)

The Attack Config macro is used to create or modify attacks. When prompted, select whether you wish to modify an existing attack or create a new one. Take note of the attacks inferred by DNDBeyond: These attacks are auto-generated and will be updated upon each execution of Initialization or Reset Properties. To preserve your changes to any attack, you should change the name of that attack. The next initialization will preserve the customized version due to the rename and re-add the original back.

![Renamed to Rapier - Sneak Attack](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_RenameAttack.png)

Other configuration details:
* Attack Bonus: The total bonus to make the attack.
* Damage Bonus: The total bonus to damage.
* Damage Die: The size of the die (i.e., number of faces). Do not use a die expression, like "1d8". Instead, just input "8".
* Number of Damage Dice: As it states, the number of damage dice dealt.
* Damage Type: Whatever damage type this attack produces.
* Extra Critical Dice: The number of additional damage dice after applying the default critical dice. **For most characters, this is 0.**
* Bonus Damage Expression: Any extra damage dealt by this attack can be provided as a dice expression. For example, extra Sneak Attack damage of 4d6 can be applied with "4d6"
* Delete Attack: You may have created a custom attack you no longer wish to use. Select this to delete the attack.

These changes are persisted in the known state of the character, on the token. Any future executions of Make Attack or Attack Config will include these attacks.

### Make Attack

When you're ready to roll an attack, use the Make Attack macro. As with other macros, your selection here can be preserved in a personal macro by enabling the Save as Macro.

![Make Attack](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_MakeAttack.png)
![Personal Make Attack](https://github.com/mr-ice/maptool-macros/blob/master/Wiki/dndb_PersonalAttackMacro.png)