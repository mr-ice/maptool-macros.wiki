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