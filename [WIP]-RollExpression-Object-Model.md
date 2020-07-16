Using the built in roll syntax in MapTool obfuscates details for more complex rolls and lacks the ability to roll back and re-roll or augment. These basic requirements and a growing host of others lead to the implementation of the RollExpression.

# Basic Properties
Every RollExpression ("expression") are expected to have the following properties, which are normally non-null but not required. Expressions are modeled as JSON objects. This will explain the literal JSON property and the accessor/mutator functions which should be used in lieu of direct JSON operations. 
### Name
```
Property: "name"
Functions: 
   name = dnd5e_RollExpression_getName.command (RollExpression)
   RollExpression = dnd5e_RollExpression_setName.command (RollExpression, name)
```

Sets the name of the expression to help identify it. Provided names are stored in an encoded format, so direct access to the "name" property is discouraged.

### Expression Type
```
Property: "expressionTypes"
Functions:
   expressionType = dnd5e_RollExpression_getExpressionType (RollExpression)
   RollExpression = dnd5e_RollExpression_setExpressionType (RollExpression, expressionType)
```
Expression Type is rudimentary way to classify expressions. An expression type has a hard-coded association to types, which drive certain behaviors when the expression is rolled. Although the native property infers multiple values, only one should be used. If an expression type doesn't have a mapping defined in the respective 'hasType' function, it will have little meaning at roll time. Because of their tight relationship, values in expressionTypes and types are practically interchangeable but doing so should be avoided. As a best practice, expressionTypes should be denoted with a leading capital case letter ("Damage") while types are always lower ("damagable"). Because it is expected to be a single value, it is stored as a string.

### Type
```
Property: "types"
Functions:
   types[] = dnd5e_RollExpression_getTypes (RollExpression)
   RollExpression = dnd5e_RollExpression_addType (RollExpression, type)
   RollExpression = dnd5e_RollExpression_setTypes (RollExpression, type[] or type...)
```
Type infers behavior for the Dice Roller. When a type or a family of types are implemented, there is typically a corresponding DiceRoller implemented to drive the behavior. If a type doesn't have a corresponding DiceRoller, it will have little meaning at roll time. Because of their tight relationship, values in expressionTypes and types are practically interchangeable but doing so should be avoided. As a best practice, expressionTypes should be denoted with a leading capital case letter ("Damage") while types are always lower ("damagable"). Since type is a multi-valued value, a JSON array or string-list may be passed for 'setTypes'. 'addType' adds a single value and should only be given a string.

### Dice Rolled
```
Property: "diceRolled"
Functions:
   number = dnd5e_RollExpression_getDiceRolled (RollExpression)
   RollExpression = dnd5e_RollExpression_setDiceRolled (RollExpression, number)
```
Represents the number of dice rolled in a single roll. For example, given the roll string "3d6+8", diceRolled would correspond to '3'.
### Dice Size
```
Property: "diceSize"
Functions:
   number = dnd5e_RollExpression_getDiceSize (RollExpression)
   RollExpression = dnd5e_RollExpression_setDiceSize (RollExpression, number)
```
Represents the size of the dice rolled. For example, given the roll string "3d6+8", dizeSize would correspond to '6'.

### Bonus
```
Property: "bonus"
Functions:
   number = dnd5e_RollExpression_getBonus (RollExpression)
   RollExpression = dnd5e_RollExpression_setBonus (RollExpression, number)
```
Represents the bonus value of the roll. For example, given the roll string "3d6+8", diceRolled would correspond to '8'.

### Rolls
```
Property: rolls
Functions:
   number = dnd5e_RollExpression_getRolls (RollExpression)
   RollExpression = dnd5e_RollExpression_setRolls (RollExpression, number)
```
Sets the total number of times the expression should be rolled. If not set, the default value is 1. When a roll is rolled more than once, additional rolls are stored in the array "totalRolls".

### Roll String
```
Property: _none_
Functions:
   String = dnd5e_RollExpression_getRollString (RollExpression)
   RollExpression = dnd5e_RollExpression_parseRoll (string)
```
Roll string is a transitive property, at best. Some rollers may actually set this property, but the "getRollString" accessor is the preferred means of fetching the roll string. Additionally, a RollExpression may be constructed using the "parseRoll" function from a passed in roll string.
### Total
```
Property: total
Functions:
   number = dnd5e_RollExpression_getTotal (RollExpression)
   number[] = dnd5e_RollExpression_getTotals (RollExpression)
   number = dnd5e_RollExpression_getAllTotal (RollExpression)
```
Returns the calculated total of the roll. This is effectively the value of "roll" added to "bonus". For expressions that were rolled more than once, "getTotals" will return an array of each corresponding total. If desired, "allTotal" returns a summation of all elements in the totals array.
### Description
```
Property: description
Functions:
   string = dnd5e_RollExpression_getDescription (RollExpression)
   RollExpression = dnd5e_RollExpression_addDescription (RollExpression, string)
   RollExpression = dnd5e_RollExpression_setDescription (RollExpression, string)
```
This is a "<br>" delimited string that holds individual descriptions added by DiceRollers.
### Output
```
Property: output
Functions:
   string = dnd5e_RollExpression_getOutput (RollExpression)
   string = dnd5e_RollExpression_buildOutput (RollExpression)
   string[] = dnd5e_RollExpression_getOutputs (RollExpression)
   string = dnd5e_RollExpression_getCombinedOutputs (RollExpression[])
```
"output" is a property, but should be treated as though it were transitive. It usually best to use "buildOutput" which constructs a default output string based on the descriptions in the expression. For an array of RollExpressions, use "getCombinedOutputs" for a single string corresponding to all expressions.
### Static Roll
```
Property: "staticRoll"
Functions:
   number = dnd5e_RollExpression_getStaticRoll (RollExpression)
   RollExpression = dnd5e_RollExpression_setStaticRoll (RollExpression, number)
```
During development and in specific game situations, forcing a roll to a specific value may be required. In addition to forcing a specific roll, "staticRoll" will send a broadcast to all players indicating the roll was forced. This is an anti-cheating measure.
### Expressions
```
Property: "expressions"
Functions:
   RollExpression[] = dnd5e_RollExpression_getExpressions (RollExpression)
   RollExpression = dnd5e_RollExpression_addExpression (RollExpression, RollExpression...)
   RollExpression = dnd5e_RollExpression_setExpressions (RollExpression, RollExpression[])
   RollExpression = dnd5e_RollExpression_mergeChildren (RollExpression)
```
RollExpressions are designed around a roll of dice monogenous in nature. However, to address the need to occasionally add other dice sizes to a single roll RollExpressions accept child expressions. For example, consider the roll string "1d20 + 1d4 + 8". That would be accomplished with child expressions in the following pattern:

```
d20Roll = dnd5e_RollExpression_parseRoll ("1d20 + 8")
d4Roll = dnd5e_RollExpression_parseRoll ("1d4")
fullRoll = dnd5e_RollExpression_addExpression (d20Roll, d4Roll)
```
Child expressions are also used to augment an expression that has already been rolled with an additional result. When a child is to be added to a rolled parent, the child should first be rolled and then added. Once a rolled expression has been added, a merge is required (To be removed as a manual requirement soon). The following example makes a d20 check and then augments the roll with a d10:
```
d20RolledArray = dnd5e_DiceRoller_roll (dnd5e_RollExpression_parseRoll ("1d20 + 8"))
d10RollArray = dnd5e_DiceRoller_roll (dnd5e_RollExpression_parseRoll ("1d10"))
d20Rolled = json.get (d20RolledArray, 0)
d10Rolled = json.get (d10RolledArray, 0)
d20RolledWithd10Rolled = dnd5e_RollExpression_addExpression (d20Rolled, d10Rolled)
d20RolledWithd10Rolled = dnd5e_RollExpression_mergeChildren (d20RolledWithd10Rolled)
```