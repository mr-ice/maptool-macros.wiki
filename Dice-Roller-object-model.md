DiceRoller objects roll provided RollExpression(s), applying any particular behavior. The primary function on DiceRoller is the "roll" function, which will always return an array of RollExpressions. A future update may change this. In addition, this framework is still somewhat fluid. Future enhancements will "loosen" the coupling of DiceRoller_roll and the association of types to their particular rollers.

Important note: DiceRoller_roll is the only function that should be used to roll an expression. The rollers documented here are delegates called by DiceRoller_roll and should not be called directly.

- [General Dice Roller](#general-dice-roller)
  * [Basic Roller](#basic-roller)
- [D&D5e Dice Rollers](#d-d5e-dice-rollers)
  * [Advantage Roller](#advantage-roller)
  * [Critable Roller](#critable-roller)
  * [Lucky Roller](#lucky-roller)
  * [Save Damage Roller](#save-damage-roller)
  * [Save Effect Roller](#save-effect-roller)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# General Dice Roller
RollExpressions may be associated with multiple behavioral types. For that behavior to be enacted, a particular DiceRoller must be implemented for that type.
## Basic Roller
```
Function:
   RollExpresison = dnd5e_DiceRoller_basicRoll (RollExpression)
```
The basic roller is the default roller and likely the only one that actually performs the roll. It will update the "roll" and "rolls" properties each time it's called.
# D&D5e Dice Rollers
## Advantage Roller
```
   RollExpression = dnd5e_DiceRoller_advantageRoll (RollExpression)
```
If the expression has the 'advantagable' type, the properties 'hasAdvantage' and 'hasDisadvantage' are evaluated. When exactly one of these properties are true, two rolls are performed and the appropriate value is selected. If both are true, only one roll is made and a description is included recognizing both properties were true.
## Critable Roller
```
   RollExpression = dnd5e_DiceRoller_critableRoll (RollExpresion, RollExpression [])
```
If the given RollExpression has a critibal type, this roller will inspect the provided array of rolled expression looking for the most recent Attack expression. If that roll value is a natural 20, the critable expression will roll additional dice. The additional dice are determined by the 'onCritAdd' property of the RollExpression.
## Lucky Roller
```
   RollExpression = dnd5e_DiceRoller_luckyRoll (RollExpression)
```
If the provided RollExpression has the 'lucky' type, this roller will check if the roll is '1'. If so, it will re-roll and save the resulting roll as the new roll
## Save Damage Roller
```
   RollExpression = dnd5e_DiceRoller_saveDamageRoll (RollExpression)
```
If the expression has the "savable" and "damageable" types, the save description will be included with the damage.
## Save Effect Roller
```
   RollExpression = dnd5e_DiceRolelr_saveEffectRoll (RollExpression)
```
If the expression is "savable" and not "damageable" types, the save description will be shown but roll values suppressed.