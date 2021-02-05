Some scenarios that may not be immediately obvious.
# I want to...
## Want to quickly turn the meters on and off
Or to put it another way, do I have to reinstall meters every time I want to get the benefit of the meters? No, you don't! Once you've installed the meters on your proxy token, all you need to do to disable them is to recycle the server. To re-enable them: Execute "Overwrite UDFs" manually. You will likely find that this proxy token becomes a development companion to your library as you continue to develop the library, allowing you to periodically check performance and debug defects throughout the life of the library.
## Wrap more than one token library
The installation interface is rather single-minded in that you can select only one token library to wrap. However, you may have two or more libraries you would like to install meters into and even have all of their meters enabled. This is totally doable and perhaps we'll extend the installation macro to be more flexible sometime in the future. You can have multiple "proxy" libraries, which can be named anything you like SO LONG AS exactly one is named 'Lib:ProfileProxy'. Profile data is stored as library properties on the token library Lib:ProfileProxy, so we need a token library with that name. However, all of the wrapper macros' UDFs are defined using the 'this' keyword:
```[h: defineFunction ('dnd5e_RollExpression_getRolls', 'dnd5e_RollExpression_getRolls@this')]```
Which allows the hosting token library to be named anything, so long as it's still a valid token library name. So this is the recipe:
1. Install meters on Token Library 1
1. Rename the new Lib:ProfilerProxy to something else (Lib:TokenLib1Proxy, even)
1. Install meters on another Token Library; rinse and repeat
1. There will be mis-defined UDFs now (for those Token Libraries you renamed). So recycle the server to reset all UDFs
1. On each Proxy library, manually execute 'Overwrite UDFs' to properly define the proxy UDFs
## Profile individual macros, or non-udf macros
To "manually" profile a macro, simply use the following template in a new macro:
```
[h: currentLevel = l4m.getCurrentMacroLogger()]
[h: macroName = YOUR MACRO NAME HERE!]
[h: libraryName = YOUR TOKEN LIBRARY NAME HERE!]
[h, macro ('monitorStart@Lib:Log4MT'): json.set ('', 'name', macroName, 'args', macro.args, 'token', libraryName)]
[r, macro (macroName + '@' + libraryName): macro.args]
[h: data = macro.return]
[h, macro ('monitorStop@Lib:Log4MT'): json.set ('', 'name', macroName, 'token', libraryname, 'return', data, 'macro-logger', currentLevel)]
[h: macro.return = data]
```
(Or just crack open one of the generated wrappers in lib:ProfilerProxy and use that as a template). With that code, you've created a new wrapper. You can manually invoke this wrapper to capture performance data or re-map it as a UDF, however you'd like.