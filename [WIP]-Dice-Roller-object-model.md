DiceRoller objects roll provided RollExpression(s), applying any particular behavior. The primary function on DiceRoller is the "roll" function, which will always return an array of RollExpressions. A future update may change this. In addition, this framework is still somewhat fluid. Future enhancements will "loosen" the coupling of DiceRoller_roll and the association of types to their particular rollers.

Important note: DiceRoller_roll is the only function that should be used to roll an expression. The rollers documented here are delegates called by DiceRoller_roll and should not be called directly.

# General Dice Roller
RollExpressions may be associated with multiple behavioral types. For that behavior to be enacted, a particular DiceRoller must be implemented for that type.
## Basic Roller
```
Function:
   RollExpresison = dnd5e_DiceRoller_basicRoll (RollExpression)
```
The basic roller is the default roller and likely the only one that actually performs the roll. It will update the "roll" and "rolls" properties each time it's called.
# D&D5e Dice Rollers
## Critable Roller
```
   RollExpression [] = dnd5e_DiceRoller_createMacro (RollExpresion, RollExpression [])
```
If the given RollExpression has a critibal type, this roller will inspect 
