# Installation
Install D&D Beyond as normal described [here](https://github.com/mr-ice/maptool-macros/wiki/D&D-Beyond-Framework#installation). In addition, drag the following token files (.rptok) to the map:
* Lib-DNDB-TestLibrary.rptok
* BaseToken30957877.rptok
* BaseToken30957978.rptok
* BaseToken30959709.rptok
* BaseToken30960137.rptok

# Executing Tests
All tests can by launched by selecting the Lib:DNDB-TestLibrary and launching the token macro "Run Tests". This macro is found in the macro group "Tests" along side the individual test macros that it will run. Alternatively, you can launch any of the Tests macros manually to execute the specific test.

Upon completion of the test, a report will be generated and sent to the log as well as chat. Test failures are identified by any indication of a difference being found between an expected and an actual value.

# Refreshing Known Values
There are two groups of known values: "Toon" group macros and "Data" group macros.
### "Toon" macro group
The Toon macro group contains macros written to function as macros. Launching any of these macros will result in the return of a Toon object for a specific character as if it were returned from DnDBeyond.com. These are written to be functioning macros intentionally to allow the D&DBeyond Framework to read their data as if they were being read from DnDBeyond.com. These macros are snapshots derived from actual D&DBeyond characters. Should they need to be refreshed to incorporate new data values or correct preserved defects, use the "Rebuild Known Static States" macro to rebuild them automatically.

### "Data" macro group
The Data macro group contains macros written to contain data, only. They do not function as macros. These are the encoded values of an expected state (BasicToon) for a specific character. When a test executes against either a static Toon (from one of the dndbt_Character macros) or against a live character from DnDBeyond.com, it will use the data in these data macros to build the expected state of that character. Use the "Rebuild Known Live States" macro to rebuild these automatically.

### Base Tokens
The Base Tokens are used as expected values for the test dndbt_Test_ApplyTokenProperties. This test will use a live character ID to build a token and apply the properties. Those properties are then compared against the respective Base Token for accuracy. Should any require a refresh to a new state, initialize them as if you would for any other character token using the Initialize DNDBeyond Character campaign macro. 