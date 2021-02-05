- [Log4MT](#log4mt)
  * [Installation](#installation)
      - [Installing Meters](#installing-meters)
    + [Logging Configuration](#logging-configuration)
      - [Key](#key)
      - [Log Level](#log-level)
      - [Categories](#categories)
  * [Active and Passive usage](#active-and-passive-usage)
      - [Active](#active)
      - [Passive](#passive)
  * [Profiling](#profiling)
  * [Stack Traces](#stack-traces)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Log4MT
Log4MT is a drop-in logging framework designed to provide granular control of macro logging. Two approaches are available: Passive - where logging can be managed for a token library without adding any new dependencies. Active - Implementers rely on Log4MT's logging functions in lieu of the core 'log' functions. Each choice has their own pros and cons. In addition to configurable logging control, Log4MT also provides profiling capability and call stack tracking.

## Installation
Log4MT is a token library with the same requirements as any other token library. No additional action is required in order to take advantage of the 'l4m' functions. However, in order to take advantage of passing log control, profiling, and call stack tracking, Meters must be installed. Meters can only be applied to macros that are called via a User Defined Function (UDF). Any library macros that are executed using the "classic" notation "[macro (MacrName@TokenLib): ]" do not support meters.

#### Installing Meters
1. Create or designate one non-token library on the map to be converted into a new library.
1. Execute the Log4MT macro "Install Meters".
1. When prompted, the first selection is to select the token library you want to install meters for.
1. The second selection is for the non-token library you designated at the beginning. Bear in mind that this activity will delete ALL macros that currently exist on the designated macro.

Once the installation process is complete, a new token library will be available labeled Lib:ProfilerProxy. It will have a wrapper macro for each UDF macro that is on the source token library. In addition, the wrapper macros will now overwrite the existing UDF definition to call the wrapper macro instead of the original macro. To revert the library's original UDF mappings, simply recycle the server or reload the campaign. Once this is done, the metered macros are disabled. They can be re-enabled by launching "Overwrite UDFs" on the Lib:ProfilerProxy token.

### Logging Configuration
Logging is configured via the "Configure Logging" macro on Lib:Log4MT. Launching it will bring up a dialog with a free-form text field (it may need to be resized manually to better view it):

![](https://github.com/mr-ice/maptool-macros/blob/128d10dce6bd82a062382a31af6754d74606baba/Wiki/l4m_cfgLogging.png?raw=true)

The configuration is a JSON object where the Key is the logger to configure and the value is the log level to define.
#### Key
The logger key is in the format of 'logger.[category].[suffix]'. 
* Category - This is a user defined value. It can be anything keeping in mind "root" is a reserved value. Levels configured for root are globally applied.
* Suffix - "logger" is used to define standard (active & passive) macro logging. "entryexit" is used to define Entry/Exit (passive only) logging. 
#### Log Level
Five values are supported (case doesn't matter): ERROR, WARN, INFO, DEBUG, TRACE. For "logger" keys, the it defines the level of log events that will be displayed in the log file. Priority starts at ERROR and increases all the way to TRACE. Log events that are generated at the same or higher priority will be sent to the log file. For instance, if a log even is generated with "l4n.info", it will only be sent to the log if the associated category is configured with INFO, DEBUG, or TRACE. "entryexit" define the threshold for which entryExit logging messages. All entryExit logging will be generated at INFO, so setting an entryExit logger to WARN will suppress that logging for the given category while setting an entryExit logger to INFO or higher will allow that same logging.
#### Categories
When executing an active log event using one of the l4m commands (like l4m.debug()), two options are expected: a category and the event message. Multiple categories can be combined together using a dot-notation, ala: ```l4m.warn("tokenMacros.attackMacro", "The attack value is " + value)``` In which case, the combined categories are 'tokenMacros' and 'attackMacro'. L4m will consult the current logger configuration for each category and apply the highest priority filter. For example, given a log configuration of:
```
{
   "logger.tokenMacros.level" : "DEBUG",
   "logger.attackMacro.level" : "ERROR"
   "logger.root.level" : "WARN"
}
```
All three categories shown here apply. Everything would be filtered against root at WARN. The attackMacro category has a lower priority of ERROR, so that log level is ignored. Finally, tokenMacros has a higher priority of DEBUG. Therefore the effective log level for the category tokenMacros.attackMacro is DEBUG.
## Active and Passive usage
#### Active
Active usage is when an implementer uses the five logging functions in their macros: l4m.trace(), l4m.debug(), l4m.info(), l4m.warn(), and l4m.error(). These functions will invoke log events at the appropriate level. When the log event is generated at run time, the logger configuration will be consulted to determine if that event should be sent to the logfile. In addition to these functions to invoke log events, corresponding "ifEnabled" functions are provided that allow the implementer to scope blocks of code around what the effective logging is for the given category. All l4m functions will log at the native log level 'INFO'.

**Usage:** 
```l4m.debug([Category,] LogEvent)```
If a Category is not passed, the root category will apply. 
```l4m.ifDebugIsEnabled (Category)```
Will return true (1) or false (0) if the passed category has the expected log level enabled.

**Benefits:**
Your macro is able to take advantage of a highly configurable logging framework, natively. There is no need to leverage meters to wrap the macros making its usage intuitive and unencumbered.

**Drawback:**
The performance difference between ```log.debug()``` and ```l4m.debug()``` is tenfold. On average, the native 'log.' functions execute within 10-20 milliseconds whereas the corresponding 'l4m.' functions average 100-200 milliseconds, per call. This can add up and potentially impact the overall performance of the macro. Further, these functions create a dependency to lib:Log4MT library. Any consumer of your libraries would also need to ensure Log4MT is also available.
#### Passive
Passive usage of the framework is when an implementer designs their macro as is typical as if Log4MT didn't exist; All log events are invoked using the native 'log.' commands. During development, the implementer can install meters (Using the 'Install Meters' macro) which creates a proxy token library. This proxy library houses UDF macros that overwrite and wrap your token library's UDFs. Once the meters are installed, the wrappers will adjust the current level of 'macro-logger' to correspond to the effective logger configuration using the UDF and the token library as a compound category. A typical flow of one of these "wrapped" macros is:
* Some macro calls your user defined function called 'myMacro', which is on the token library lib:myToken
* The wrapper 'myMacro@Lib:ProfilerProxy' will be called instead
* The wrapper will get the effective log level for "lib:myToken.myMacro" and set 'macro-logger' to that level
* The wrapper will then invoke the actual macro 'myMacro', passing whatever arguments that it was given
* As myMacro executes, the native 'log.' functions will be invoked and those that are invoked at the appropriate priority corresponding to the configured logger will be sent to the log file.
* myMacro will return, possibly with return data. The wrapper macro will then revert the 'macro-logger' to its previous level and then exit, passing back whatever return data it was given

**Benefits:**
The developer writes their macro without creating any new dependencies to another library. They also leverage the native 'log.' functions in whatever manner they desire. When meters are not enabled, as would be the case when the token library is being used for its intended purpose, there is no added performance impact. Also, this is the only way to get the generated Entry/Exit logging.

**Drawback:**
This is an even bigger performance impact and causes a definite impact. The mitigation to this is that:
* This is intended to be used in a development situation, where performance is not critical
* These meters can be easily and quickly disabled and reenabled as the developer requires
## Profiling
In addition to the enhanced logging configuration, the installed meters will also capture execution times allowing you to evaluate execution performance. Once Meters are installed and they are enabled, execute your macros as desired. Then use the "Build Profiler Report" to generate CSV performance data. There is a caveat to this data in that the values are inflated as any macros that are deeper in the call stack will include the overhead of the wrapper macros within their call stack. Therefore the timing information has to be taken with a grain of salt as they don't reflect a true native execution profile. However, they do provide a benchmark that can be used to gauge future performance improvements against.
## Stack Traces
Often during macro development, we encounter errors that abnormally terminate the macro execution early. It may not be clear which macro was the one that terminated. Or if it is, it may not be clear what the call stack was that got the execution there in the first place. Both question are solved when meters are installed and the macro crashes. When that happens, use the "Call Stack" macro to show the last known call stack. Keep in mind that this value must manually be cleared for any abnormal termination. Otherwise it will tend to grow in size as new exceptions occur.