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

### 
