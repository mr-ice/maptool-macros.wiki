The D&D Beyond Framework is a work in progress and there are several character features that are not yet incorporated in the rendering of the data. So to allow users to effectively use the framework in spite of deficiencies, the user can override incorrectly detected values.

1. Print the current BasicToon using the token macro "Print Basic Toon". A JSON object will be printed out to chat (to yourself).
2. Copy the JSON to a text editor and remove keys not pertinent to this exercise. Keep in mind, any key that contains an array or a number of child objects must be redefined in its entirety. For example, if one Skill is wrong, the entire Skills array will have to be defined in this override object.
3. Edit the token --> Config and change Properties from Basic to DNDebug
4. Back on the Properties tab, there will only be one property available, _dndb_OverrideBasicToon. Input the overridden key as a single JSON object. Example:
```
{
   "senses":   [
      {
         "name": "Darkvision",
         "distance": 120
      },
      {
         "name": "Blindsight",
         "distance": 60
      }
   ]
}
```
5. Save the token. Note that it's important to save the token while the Properties type is still set to _dndb_OverrideBasicToon. You can then revisit the configuration and reset it back to Basic.