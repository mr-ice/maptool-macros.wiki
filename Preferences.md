This document describes the Preferences model and how an implementer would create new preferences.


# Campaign Preferences
These are preferences that apply on a campaign-wide basis. While campaign preferences do not need to overlap with token preferences, when they do the token preference takes precedence. These preferences are stored on the library token Lib:CampaignPreferences in the property _dnd5e_campaignPreferences.

# Token Preferences
These are preferences that apply only to the token. Token preferences are stored on the token in the property _dnd5e_Preferences_User.

# Preference Registry
The Preference Registry is a JSON map of valid preference keys. The purpose of the registry is to provide the data required to prompt the user allowing the user to configure their preferences. The preference registry is updated by the implementer any time a new preference needs to be added or an existing one should be changed or removed. The object is persisted on Lib:DnD5e as a data macro Data_Preference_Registry. 

# Cascading Preference Registries
In addition, Lib:DnDBeyond defines its own Data_Preference_Registry for preferences relevant only to the Lib:DnDBeyond macros. This registry is cascaded together with 5e's registry whenever the DNDBeyond Configure Preferences macro is executed. When the DnD5e Configure Preferences macro is executed, only the 5e registry is leveraged.

# Implementing Preferences
1. Implement the consumers of the preference, calling dnd5e_Preference_getPreference to retrieve the stored value. While optional, macros can manage token preference using dnd5e_Preference_setPreference. To set 
 a campaign preference, one must call setCampaignPreferences@Lib:CampaignPreferences. However, most times it's sufficient to let the user configure it via the relevant Configure Preferences macro.
1. Use the "Manage Preference Registry" macro to define the preference in the registry. There is a Manage Preference Registry on both Lib:DnD5e and Lib:DnDBeyond. If the preference is leveraged in a DnDBeyond macro, it should be registered in Lib:DnDBeyond.